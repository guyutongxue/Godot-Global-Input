cmake_minimum_required(VERSION 3.13)
project(GlobalInput LANGUAGES CXX)

if(CMAKE_CXX_COMPILER_ID STREQUAL "MSVC")
	if(NOT CMAKE_BUILD_TYPE MATCHES "Debug")
		string(REGEX REPLACE "/RTC(su|[1su])" "" CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS}")
		string(REPLACE "/RTC1" "" CMAKE_CXX_FLAGS_DEBUG ${CMAKE_CXX_FLAGS_DEBUG})
	endif()
endif()

set(GODOT_GDEXTENSION_DIR "${CMAKE_CURRENT_SOURCE_DIR}/godot-cpp/gdextension" CACHE STRING
	"Path to a custom directory containing GDExtension interface header and API JSON file")
set(GODOT_CUSTOM_API_FILE "" CACHE FILEPATH
	"Path to a custom GDExtension API JSON file (takes precedence over gdextension_dir)")

option(GODOT_GENERATE_TEMPLATE_GET_NODE "Generate a template version of the Node class's get_node." ON)

set(GODOT_PRECISION "single" CACHE STRING "Floating-point precision level (single|double)")

option(GODOT_DISABLE_EXCEPTIONS "Force disabling exception handling code" ON)

set(GODOT_SYMBOL_VISIBILITY "hidden" CACHE STRING "Symbols visibility on GNU platforms (auto|visible|hidden)")
set_property(CACHE GODOT_SYMBOL_VISIBILITY PROPERTY STRINGS "auto;visible;hidden")

option(GODOT_SYSTEM_HEADERS "Expose headers as SYSTEM." ON)
option(GODOT_WARNING_AS_ERROR "Treat warnings as errors" OFF)

add_subdirectory(godot-cpp)

get_property(_is_multi_config GLOBAL PROPERTY GENERATOR_IS_MULTI_CONFIG)
if(_is_multi_config)
	get_target_property(_gcpp_flags godot-cpp COMPILE_FLAGS)
	if(_gcpp_flags)
		string(REGEX REPLACE "/MD[d]?" "" _gcpp_flags_fixed "${_gcpp_flags}")
		set_target_properties(godot-cpp PROPERTIES COMPILE_FLAGS "${_gcpp_flags_fixed}")
	endif()

	set(BITS 32)
	if(CMAKE_SIZEOF_VOID_P EQUAL 8)
		set(BITS 64)
	endif()
	string(TOLOWER "${CMAKE_SYSTEM_NAME}" _SYSTEM_NAME)
	set_target_properties(godot-cpp PROPERTIES
		OUTPUT_NAME "godot-cpp.${_SYSTEM_NAME}.$<LOWER_CASE:$<CONFIG>>.${BITS}")
endif()

add_subdirectory(src)
