cmake_minimum_required(VERSION 3.10)
project(qrcodegen C)

add_library(qrcodegen STATIC qrcodegen.c)

add_executable(qrcodegen-demo qrcodegen-demo.c)
target_link_libraries(qrcodegen-demo qrcodegen)
target_include_directories(qrcodegen-demo PRIVATE include)
target_compile_definitions(qrcodegen-demo PRIVATE STB_IMAGE_WRITE_IMPLEMENTATION)