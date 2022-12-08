
#!/bin/bash
# Copyright © Huawei Technologies Co., Ltd. 2010-2019. All rights reserved.

#编译
compile_cmake() {
    sh ${TOP_ECS_DIR}/build/common/compile_cmake.sh
    if [ $? -ne 0 ];then logger error "compile_cmake.sh return error..."; return 1; fi
    return 0
}

product_pack() {
    product_pack_log=${CACHE}/product_pack_${PROD_NAME}.log
    logger info "product_pack_${PROD_NAME} begin, please see log in ${product_pack_log}"
    python3 ${TOP_ECS_DIR}/tools/translationXml/src/product_pack.py ${PROD_NAME} ${CACHE} ${TOP_ECS_DIR} > ${product_pack_log}
    if [ $? -ne 0 ];then
        cat ${product_pack_log}
        logger error "${COLOR_RED}product_pack.py '${PROD_NAME}' return error ...${COLOR_END}";
        return 1;
    fi
    return 0
}

fun_list=(compile_cmake product_pack)

for i in ${fun_list[@]}
do
{
    set +euo pipefail # 关闭 euo pipefail 否则无法抓取返回值
    $i
    if [ $? -ne 0 ];then
        kill -INT -$$
        if [ $? -ne 0 ];then
                    kill -INT $$ # 由于jenkins使用.sh文件嵌套调用 build.sh 此处保证单一线程失败后jenkins中编译结束
        fi
    fi
}&
done
wait # 要有wait，等待所有线程结束