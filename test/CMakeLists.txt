#
# Copyright 2010 Eugene Gershnik
#
# Use of this source code is governed by a BSD-style
# license that can be found in the LICENSE file or at
# https://github.com/gershnik/sys_string/blob/master/LICENSE.txt
#

include(FetchContent)
include(FindICU)

option(SYS_STRING_TESTS_SANITIZE "Build tests with ASan + UBSan" OFF)

FetchContent_Declare(doctest
    URL  https://raw.githubusercontent.com/doctest/doctest/v2.5.2/doctest/doctest.h
    DOWNLOAD_NO_EXTRACT TRUE
    SOURCE_DIR downloaded/doctest
)

FetchContent_MakeAvailable(doctest)

find_package(ICU 67 COMPONENTS uc)

if (EMSCRIPTEN)
    if (NOT NODE_JS_EXECUTABLE)
        message(FATAL_ERROR "cannot fine node.js executable in PATH: $ENV{PATH}")
    endif()
    
    message(CHECK_START "Checking if ${NODE_JS_EXECUTABLE} supports wasm:js-string")

    execute_process(
        COMMAND ${NODE_JS_EXECUTABLE} ${CMAKE_CURRENT_LIST_DIR}/check-wasm-js-string.js 
        RESULT_VARIABLE NODE_JS_HAS_WASM_JS_STRING_RESULT
    )

    if (${NODE_JS_HAS_WASM_JS_STRING_RESULT} EQUAL 0)
        set(NODE_JS_HAS_WASM_JS_STRING TRUE)
        message(CHECK_PASS "Success")
    else()
        set(NODE_JS_HAS_WASM_JS_STRING FALSE)
        message(CHECK_FAIL "Failure")
    endif()

endif()

if(${Python3_Development_FOUND} AND ${Python3_Interpreter_FOUND})
    include_directories(
    SYSTEM
        ${Python3_INCLUDE_DIRS}
    )

    link_libraries(
        ${Python3_LIBRARIES}
    )

    set(CMAKE_MSVCIDE_RUN_PATH ${Python3_RUNTIME_LIBRARY_DIRS})
endif()

if ("${CMAKE_CXX_COMPILER_FRONTEND_VARIANT}" STREQUAL "MSVC")
    set(FRONT_MSVC True)
else()
    set(FRONT_MSVC False)
endif()

set (CLANG_CL "$<AND:$<BOOL:${FRONT_MSVC}>,$<CXX_COMPILER_ID:Clang>>")
set (CLANG_NORMAL "$<AND:$<NOT:$<BOOL:${FRONT_MSVC}>>,$<CXX_COMPILER_ID:Clang>>")

set (CXX_STANDARDS 20)

if(cxx_std_23 IN_LIST CMAKE_CXX_COMPILE_FEATURES)
    list(APPEND CXX_STANDARDS 23)
endif()

if(cxx_std_26 IN_LIST CMAKE_CXX_COMPILE_FEATURES)
    list(APPEND CXX_STANDARDS 26)
endif()

foreach(STD ${CXX_STANDARDS})
    set(CXX_STANDARD_${STD} ${STD})
endforeach()


if (WIN32)

    set (STORAGE_TYPES
        bstr
        hstring
        win_gen
        unix_gen
    )

    if (${Python3_Development_FOUND} AND ${Python3_Interpreter_FOUND})

        list(APPEND STORAGE_TYPES python)

    endif()

elseif(${CMAKE_SYSTEM_NAME} STREQUAL "Darwin")

    set (STORAGE_TYPES
        cfstr
        unix_gen
    )

    if (${Python3_Development_FOUND} AND ${Python3_Interpreter_FOUND})

        list(APPEND STORAGE_TYPES python)

    endif()

elseif (${CMAKE_SYSTEM_NAME} STREQUAL Android)

    set (STORAGE_TYPES
        andr
        unix_gen
    )

elseif (DEFINED EMSCRIPTEN)

    set (STORAGE_TYPES
        emscr
        unix_gen
    )

else()

    set (STORAGE_TYPES
        def
    )

    if (${Python3_Development_FOUND} AND ${Python3_Interpreter_FOUND})

        list(APPEND STORAGE_TYPES python)

    endif()

endif()

set(STORAGE_FLAG_def "")
set(STORAGE_FLAG_bstr SYS_STRING_WIN_BSTR=1)
set(STORAGE_FLAG_hstring SYS_STRING_WIN_HSTRING=1)
set(STORAGE_FLAG_win_gen "")
set(STORAGE_FLAG_cfstr "")
set(STORAGE_FLAG_andr "")
set(STORAGE_FLAG_unix_gen SYS_STRING_USE_GENERIC=1)
set(STORAGE_FLAG_python SYS_STRING_USE_PYTHON=1)

if (${CMAKE_SYSTEM_NAME} STREQUAL Android)
    set(ANDROID_TEST_DIR /data/local/tmp/sys_string_test)
    set(ANDROID_SDK_DIR ${CMAKE_ANDROID_NDK}/../..)
    set(ADB ${ANDROID_SDK_DIR}/platform-tools/adb)

    if("${CMAKE_SIZEOF_VOID_P}" STREQUAL "4")
        set(ANDROID_LD_LIBRARY_PATH /apex/com.android.art/lib:/apex/com.android.runtime/lib)
    else()
        set(ANDROID_LD_LIBRARY_PATH /apex/com.android.art/lib64:/apex/com.android.runtime/lib64)
    endif()

endif()


add_custom_target(tests ALL)

set(TEST_SRCIPT 
"
cmake_path(GET EXECUTABLE FILENAME exefilename)

macro(run)
    execute_process(COMMAND \${ARGV} COMMAND_ERROR_IS_FATAL ANY)
endmacro()
")

if (${CMAKE_SYSTEM_NAME} STREQUAL Android)
    string(APPEND TEST_SRCIPT "
run(${ADB} shell mkdir -p ${ANDROID_TEST_DIR})
run(${ADB} push \${EXECUTABLE} ${ANDROID_TEST_DIR})
run(${ADB} shell LD_LIBRARY_PATH=${ANDROID_LD_LIBRARY_PATH} ${ANDROID_TEST_DIR}/\${exefilename} -ni -fc)
")
elseif (CMAKE_CROSSCOMPILING)
    string(APPEND TEST_SRCIPT "
run(${CMAKE_CROSSCOMPILING_EMULATOR} \${EXECUTABLE} -ni -fc)
")
elseif(SYS_STRING_COLLECT_COVERAGE AND ${CMAKE_SYSTEM_NAME} STREQUAL Darwin AND CMAKE_CXX_COMPILER_ID STREQUAL "AppleClang")
    string(APPEND TEST_SRCIPT "
run(${CMAKE_COMMAND} -E env LLVM_PROFILE_FILE=${CMAKE_CURRENT_BINARY_DIR}/coverage/\${exefilename}.profraw \${EXECUTABLE} -ni -fc)
run(xcrun llvm-profdata merge -sparse ${CMAKE_CURRENT_BINARY_DIR}/coverage/\${exefilename}.profraw -o ${CMAKE_CURRENT_BINARY_DIR}/coverage/\${exefilename}.profdata)
run(xcrun llvm-cov show -format=html 
            -Xdemangler=c++filt -Xdemangler -n
            -show-regions=1
            -show-instantiations=0
            #-show-branches=count
            #-show-instantiation-summary=1
            -ignore-filename-regex=test/.\\*
            -output-dir=${CMAKE_CURRENT_BINARY_DIR}/coverage/\${exefilename}
            -instr-profile=${CMAKE_CURRENT_BINARY_DIR}/coverage/\${exefilename}.profdata 
            \${EXECUTABLE})
")
else()
    string(APPEND TEST_SRCIPT "
run(\${EXECUTABLE} -ni -fc)
")
endif()

file(WRITE ${CMAKE_CURRENT_BINARY_DIR}/run-test.cmake ${TEST_SRCIPT})

set(LIB_TYPES " ")
if (ICU_FOUND AND ICU_UC_FOUND)
    list(APPEND LIB_TYPES _icu)
endif()
    
foreach(STANDARD_SUFFIX ${CXX_STANDARDS})
foreach(STORAGE_SUFFIX ${STORAGE_TYPES})
foreach(LIB_SUFFIX ${LIB_TYPES})

    string(STRIP ${LIB_SUFFIX} LIB_SUFFIX)

    set(TEST_SUFFIX ${STANDARD_SUFFIX}${STORAGE_SUFFIX}${LIB_SUFFIX})

    if (SYS_STRING_TEST_SHARED)
        add_library(test-${TEST_SUFFIX} SHARED EXCLUDE_FROM_ALL)
    else()
        add_executable(test-${TEST_SUFFIX} EXCLUDE_FROM_ALL)
    endif()

    set_target_properties(test-${TEST_SUFFIX} PROPERTIES
        CXX_STANDARD ${CXX_STANDARD_${STANDARD_SUFFIX}}
        CXX_STANDARD_REQUIRED OFF
        CXX_EXTENSIONS OFF
        CXX_VISIBILITY_PRESET hidden
        VISIBILITY_INLINES_HIDDEN ON
        XCODE_GENERATE_SCHEME TRUE
        XCODE_SCHEME_ARGUMENTS "-ni;-nc"
    )

    target_include_directories(test-${TEST_SUFFIX}
    PRIVATE
        ${CMAKE_CURRENT_BINARY_DIR}/downloaded
    )

    target_compile_options(test-${TEST_SUFFIX} PRIVATE
        $<$<CXX_COMPILER_ID:MSVC>:/utf-8;/W4;/WX;/wd5285>
        $<$<CXX_COMPILER_ID:AppleClang>:-Wall;-Wextra;-pedantic;-Wno-self-assign-overloaded;-Wno-self-move>
        $<${CLANG_NORMAL}:-Wall;-Wextra;-pedantic;-Wno-self-assign-overloaded;-Wno-self-move>
        $<${CLANG_CL}:/W4;/WX;-Wno-self-assign-overloaded;-Wno-self-move>
        $<$<CXX_COMPILER_ID:GNU>:-Wall;-Wextra;-pedantic;-fconcepts-diagnostics-depth=100>
    )

    if(SYS_STRING_TESTS_SANITIZE)
        target_compile_options(test-${TEST_SUFFIX} PRIVATE
            $<$<CXX_COMPILER_ID:AppleClang,GNU>:-fsanitize=address,undefined;-fno-sanitize-recover=undefined;-fno-omit-frame-pointer>
            $<${CLANG_NORMAL}:-fsanitize=address,undefined;-fno-sanitize-recover=undefined;-fno-omit-frame-pointer>
            $<${CLANG_CL}:-fsanitize=address,undefined;-fno-sanitize-recover=undefined>
            $<$<CXX_COMPILER_ID:MSVC>:/fsanitize=address;/bigobj>
        )
        target_link_options(test-${TEST_SUFFIX} PRIVATE
            $<$<CXX_COMPILER_ID:AppleClang,GNU>:-fsanitize=address,undefined>
            $<${CLANG_NORMAL}:-fsanitize=address,undefined>
        )
    endif()

    if (EMSCRIPTEN)
        target_compile_options(test-${TEST_SUFFIX} PRIVATE
            -sSTRICT -sNO_DISABLE_EXCEPTION_CATCHING
        )

        if (STORAGE_SUFFIX STREQUAL "emscr")
            target_compile_definitions(test-${TEST_SUFFIX} PRIVATE
                SYS_STRING_USE_WASM_JS_STRING=$<IF:$<BOOL:${NODE_JS_HAS_WASM_JS_STRING}>,1,0>
            )
            target_compile_options(test-${TEST_SUFFIX} PRIVATE
                -sMAIN_MODULE=2 
            )
        endif()
    endif()

    target_compile_definitions(test-${TEST_SUFFIX} PRIVATE
        ${STORAGE_FLAG_${STORAGE_SUFFIX}}
    )

    if ("${LIB_SUFFIX}" STREQUAL "_icu")
        target_compile_definitions(test-${TEST_SUFFIX} PRIVATE
            SYS_STRING_USE_ICU=1
        )
        target_include_directories(test-${TEST_SUFFIX}
        PRIVATE
            ${ICU_INCLUDE_DIR}
        )
        target_link_libraries(test-${TEST_SUFFIX} PRIVATE
            ICU::uc
        )
    endif()

    target_link_options(test-${TEST_SUFFIX} PRIVATE
        $<$<PLATFORM_ID:Android>:-Wl,--export-dynamic>
    )

    if (EMSCRIPTEN)
        target_link_options(test-${TEST_SUFFIX} PRIVATE
            -sSTRICT -sNO_DISABLE_EXCEPTION_CATCHING
        )

        if (STORAGE_SUFFIX STREQUAL "emscr")
            target_link_options(test-${TEST_SUFFIX} PRIVATE
                -sMAIN_MODULE=2
                -sERROR_ON_UNDEFINED_SYMBOLS=0
                -sWARN_ON_UNDEFINED_SYMBOLS=0
                --pre-js ${CMAKE_CURRENT_LIST_DIR}/prefix.js
                -sINCOMING_MODULE_JS_API=arguments,canvas,monitorRunDependencies,print,setStatus>
            )
            set_target_properties(test-${TEST_SUFFIX} PROPERTIES LINK_DEPENDS ${CMAKE_CURRENT_LIST_DIR}/prefix.js)
        endif()
    endif()

    if (SYS_STRING_COLLECT_COVERAGE)

        target_compile_options(test-${TEST_SUFFIX} PRIVATE
            $<$<CXX_COMPILER_ID:AppleClang>:-fprofile-instr-generate -fcoverage-mapping>
        )
        target_link_options(test-${TEST_SUFFIX} PRIVATE
            $<$<CXX_COMPILER_ID:AppleClang>:-fprofile-instr-generate -fcoverage-mapping>
        )

    endif()

    target_link_libraries(test-${TEST_SUFFIX} PRIVATE
        
        sys_string::sys_string

        "$<$<PLATFORM_ID:Darwin>:-framework CoreFoundation>"
        "$<$<PLATFORM_ID:Windows>:runtimeobject.lib>"
        "$<$<PLATFORM_ID:Emscripten>:embind>"
                
        "$<$<PLATFORM_ID:Android>:log>" 
    )

    if (SYS_STRING_TEST_SHARED)

        target_compile_definitions(test-${TEST_SUFFIX} PUBLIC

            SYS_STRING_TEST_SHARED=1
        )
    
    endif()

    target_sources(test-${TEST_SUFFIX} PRIVATE

        test_main.cpp
        test_general.cpp
        test_builder.cpp
        test_utf_iteration.cpp
        test_utf_util.cpp
        test_grapheme.cpp
        test_grapheme_data.h
        test_grapheme_data_15.h
        test_grapheme_data_16.h
        test_grapheme_data_17.h
        test_normalization.cpp
        test_normalization_data.h
        test_generic.cpp
        test_python.cpp
        "$<$<CXX_COMPILER_ID:AppleClang>:test_apple.mm>"
        "$<$<PLATFORM_ID:Android>:test_android.cpp>" 
        "$<$<PLATFORM_ID:Windows>:test_windows.cpp>" 
        "$<$<PLATFORM_ID:Linux>:test_linux.cpp>" 
        "$<$<PLATFORM_ID:Emscripten>:test_javascript.cpp>" 
    )
    

    add_dependencies(tests test-${TEST_SUFFIX})

    add_test(
        NAME "test-${TEST_SUFFIX}"
        COMMAND ${CMAKE_COMMAND} 
            -DEXECUTABLE=$<TARGET_FILE:test-${TEST_SUFFIX}>
            -P ${CMAKE_CURRENT_BINARY_DIR}/run-test.cmake
    )

endforeach()
endforeach()
endforeach()

if(${CMAKE_SYSTEM_NAME} STREQUAL Windows AND ${Python3_Development_FOUND} AND ${Python3_Interpreter_FOUND})
    file(GENERATE OUTPUT pythonloc.txt
        CONTENT ${Python3_RUNTIME_LIBRARY_DIRS}
    )
endif()

