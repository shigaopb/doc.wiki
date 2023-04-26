socketInfo->socketFd = socket(PF_PACKET, SOCK_RAW, htons(ETH_P_ALL));
    if (socketInfo->socketFd < 0) {
        AL_Free(socketInfo);
        return NULL;
    }

    (void)memset_s(&ifr, sizeof (ifr), 0, sizeof (ifr));
    ret = sprintf_s(ifr.ifr_name, sizeof(ifr.ifr_name), "%s", ethName);
    if (ret < 0 || (ioctl(socketInfo->socketFd, SIOCGIFHWADDR, &ifr)) < 0) {
        NET_ERR("socket init get eth dev failed.\n");
        DestorySocket(socketInfo);
        return NULL;
    }
    ret = memcpy_s(socketInfo->srcMac, NET_MAC_BYTE_MAX, ifr.ifr_hwaddr.sa_data, NET_MAC_BYTE_MAX);
    if (ret != ECS_EOK) {
        DestorySocket(socketInfo);
        return NULL;
    }
    socketInfo->device.sll_family = PF_PACKET;
    socketInfo->device.sll_halen = ETH_ALEN;
    socketInfo->device.sll_ifindex = (INT32)if_nametoindex((CHAR *)ethName);
    socketInfo->device.sll_protocol = (__be16)htons(ETH_P_ALL);
    ret = memcpy_s(socketInfo->device.sll_addr, ETH_ALEN, socketInfo->srcMac, ETH_ALEN);
    if (ret != ECS_EOK) {
        DestorySocket(socketInfo);
        return NULL;
    }

    if (bind(socketInfo->socketFd, (struct sockaddr *) &(socketInfo->device), sizeof(socketInfo->device)) == -1) {
        DestorySocket(socketInfo);
        return NULL;
    }







thread create
    INT32 ret;
    pthread_t threadId = 0;
    pthread_attr_t threadAttr;
    struct sched_param threadSched = { 0 };

    (VOID)pthread_attr_init(&threadAttr);
    (VOID)pthread_attr_setdetachstate(&threadAttr, PTHREAD_CREATE_DETACHED);

    (VOID)pthread_attr_setschedpolicy(&threadAttr, SCHED_RR);
    (VOID)pthread_attr_getschedparam(&threadAttr, &threadSched);
    threadSched.sched_priority = 0;
    (VOID)pthread_attr_setschedparam(&threadAttr, &threadSched);

    ret = pthread_create(&threadId, &threadAttr, threadFunc, threadArgs);
    (VOID)pthread_attr_destroy(&threadAttr);

//Send&recv
INT32 ret;
    INT32 msgLen = 0;
    UINT8 recvBuf[NET_MSG_BUFFER_SIZE + 1];
    struct timeval timeout;
    fd_set fds;
    struct sockaddr_in clientAddr;
    socklen_t len;

    FD_ZERO(&fds);
    FD_SET(socketRecv->socketFd, &fds);

    timeout.tv_sec = 0;
    timeout.tv_usec = NET_MAIN_DELAY_MAX; // 100ms周期
    ret = select(socketRecv->socketFd + 1, &fds, NULL, NULL, &timeout);
    if (ret < 0) {
        NET_ERR("socket select fail. (ret=0x%x)\n", ret);
        return NET_ERR_NO_MSG;
    }

    if (ret == 0) {
        /* 等待超时 */
        return NET_ERR_TIMEOUT;
    }

    len = (socklen_t)(sizeof(clientAddr));
    bzero(recvBuf, sizeof(recvBuf));
    if (FD_ISSET(socketRecv->socketFd, &fds)) {
        msgLen = (INT32)recvfrom(socketRecv->socketFd, recvBuf, sizeof(recvBuf),
            0, (struct sockaddr*)&clientAddr, &len);
        if (msgLen == -1) {
            /* 没有消息 */
            return NET_ERR_NO_MSG;
        }
        if (socketRecv->debugFlag == 1) {
            NET_INFO("[%s]recv %d data : ", socketRecv->ethName, msgLen);
            NET_PrintData(recvBuf, msgLen);
        }

        ret = (INT32)sendto(socketSend->socketFd, (void*)recvBuf, msgLen, 0,
            (struct sockaddr*)&(socketSend->device), sizeof(socketSend->device));
        if (ret > 0) {
            if (socketSend->debugFlag == 1) {
                NET_INFO("[%s]send %d(%d) data :", socketSend->ethName, ret, msgLen);
                NET_PrintData(recvBuf, ret);
            }
        }
    }