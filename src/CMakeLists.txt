set(SOURCES
	global_input.cpp
	register_types.cpp
)

add_library(GlobalInput SHARED ${SOURCES})

target_compile_features(GlobalInput PRIVATE cxx_std_17)

target_include_directories(GlobalInput PRIVATE
	${CMAKE_CURRENT_SOURCE_DIR}
	${CMAKE_SOURCE_DIR}/godot-cpp/include
	${CMAKE_SOURCE_DIR}/godot-cpp/gen/include
	${CMAKE_SOURCE_DIR}/godot-cpp/gdextension
)

target_link_libraries(GlobalInput PRIVATE godot-cpp)

if(WIN32)
	target_link_libraries(GlobalInput PRIVATE user32)

	if(MSVC)
		target_compile_definitions(GlobalInput PRIVATE NOMINMAX)
		target_compile_options(GlobalInput PRIVATE /utf-8)

		if(GODOT_DISABLE_EXCEPTIONS)
			target_compile_definitions(GlobalInput PRIVATE _HAS_EXCEPTIONS=0)
		endif()
	else()
		set_target_properties(GlobalInput PROPERTIES
			LINK_FLAGS "-static-libgcc -static-libstdc++"
		)
	endif()
elseif(APPLE)
	target_link_libraries(GlobalInput PRIVATE
		"-framework CoreFoundation"
		"-framework ApplicationServices"
	)
elseif(UNIX)
	find_package(Threads REQUIRED)
	target_link_libraries(GlobalInput PRIVATE Threads::Threads)

	set_target_properties(GlobalInput PROPERTIES
		INSTALL_RPATH "$ORIGIN:$ORIGIN/GI/linux"
	)
endif()

set(BITS 32)
if(CMAKE_SIZEOF_VOID_P EQUAL 8)
	set(BITS 64)
endif()

string(TOLOWER "${CMAKE_SYSTEM_NAME}" SYSTEM_NAME)

get_property(_is_multi_config GLOBAL PROPERTY GENERATOR_IS_MULTI_CONFIG)
if(_is_multi_config)
	set(OUTPUT_NAME "GlobalInput.${SYSTEM_NAME}.$<LOWER_CASE:$<CONFIG>>.${BITS}")
else()
	string(TOLOWER "${CMAKE_BUILD_TYPE}" BUILD_TYPE)
	set(OUTPUT_NAME "GlobalInput.${SYSTEM_NAME}.${BUILD_TYPE}.${BITS}")
endif()

set_target_properties(GlobalInput PROPERTIES
	PREFIX ""
	CXX_EXTENSIONS OFF
	POSITION_INDEPENDENT_CODE ON
	LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin"
	RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin"
	ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin"
	OUTPUT_NAME "${OUTPUT_NAME}"
)
