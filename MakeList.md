add_library(llt_pmac_obj OBJECT)
target_include_directories(llt_pmac_obj PRIVATE
    ${TOP_DIR}/src/inc
)
target_sources(llt_pmac_obj PRIVATE
    ${TOP_DIR}/src/partsdriver/pmac/ecs_pmac_hdi.c
)
target_link_libraries(llt_pmac_obj PUBLIC $<BUILD_INTERFACE:intf_llt_src>)
add_library(llt_pmac_simulator_obj OBJECT)