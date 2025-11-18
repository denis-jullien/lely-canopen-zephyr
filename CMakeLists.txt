# SPDX-License-Identifier: Apache-2.0

if(CONFIG_LELY_CANOPEN)

    zephyr_include_directories(
            # relevant header are axplicitly included
            ${CMAKE_CURRENT_SOURCE_DIR}/lely-core/include
            #${CMAKE_CURRENT_SOURCE_DIR}/include
    )

    zephyr_library()

    zephyr_compile_definitions(
            LELY_NO_MALLOC
            LELY_NO_THREADS
            #          LELY_NO_ERRNO
            #          LELY_NO_STDIO
            LELY_HAVE_TIMESPEC=1
            LELY_HAVE_ITIMERSPEC=1
            LELY_NO_CO_DCF
            #          LELY_NO_DIAG
            #          LELY_NO_CO_MASTER
            LELY_NO_CO_NG
            #          LELY_NO_CO_NMT_BOOT
            #          LELY_NO_CO_NMT_CFG
            LELY_NO_CO_ECSS_REDUNDANCY
            LELY_NO_CO_OBJ_NAME # use free and realloc
    )

    # Lely util sources
    zephyr_library_sources(
            lely-core/lib/util/bits.c
            lely-core/lib/util/dllist.c
            lely-core/lib/util/endian.c
            lely-core/lib/util/time.c
            lely-core/lib/util/rbtree.c
            lely-core/lib/util/error.c
            lely-core/lib/util/diag.c
            lely-core/lib/util/mempool.c
            lely-core/lib/util/pheap.c
            lely-core/lib/util/memory.c
            lely-core/lib/util/membuf.c

            lely-core/lib/util/util.h
    )

    # Lely CAN sources
    zephyr_library_sources(
            lely-core/lib/can/buf.c
            lely-core/lib/can/msg.c
            lely-core/lib/can/net.c
    )

    # Lely CANopen sources
    zephyr_library_sources(
            lely-core/lib/co/co.h
            lely-core/lib/co/nmt_boot.h
            lely-core/lib/co/nmt_cfg.h
            lely-core/lib/co/nmt_hb.h
            lely-core/lib/co/sdo.h

            lely-core/lib/co/crc.c
            lely-core/lib/co/dev.c
            lely-core/lib/co/csdo.c
            lely-core/lib/co/emcy.c
            lely-core/lib/co/nmt.c
            lely-core/lib/co/val.c
            lely-core/lib/co/obj.c
            lely-core/lib/co/sdo.c
            lely-core/lib/co/nmt.c
            lely-core/lib/co/nmt_hb.c
            lely-core/lib/co/nmt_boot.c
            lely-core/lib/co/nmt_cfg.c
            lely-core/lib/co/pdo.c
            lely-core/lib/co/type.c
    )

    # Zephyr glue
   # zephyr_library_sources(
       #     src/canopen_zephyr.c
    #)



endif()