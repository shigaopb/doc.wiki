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