# Add the RubberBand source
CPMAddPackage(NAME RUBBERBAND GITHUB_REPOSITORY breakfastquay/rubberband GIT_TAG "v4.0.0")
add_library(rubberband_lib STATIC ${RUBBERBAND_SOURCE_DIR}/single/RubberBandSingle.cpp)
target_include_directories(rubberband_lib PUBLIC ${RUBBERBAND_SOURCE_DIR})
target_compile_features(rubberband_lib PUBLIC cxx_std_14)

if(APPLE)
    find_library(ACCELERATE_FRAMEWORK Accelerate)
    target_link_libraries(rubberband_lib PUBLIC ${ACCELERATE_FRAMEWORK})
endif()

if(WIN32)
    target_compile_definitions(rubberband_lib PRIVATE
        NOMINMAX
        WIN32_LEAN_AND_MEAN
    )
endif()

if(NOT MSVC)
    target_compile_options(rubberband_lib PRIVATE $<$<CONFIG:Debug>:-O3>)
endif()

# Create the project library
add_library(rubberband MODULE rubberband.cpp)
add_library(rubberBandPS STATIC rubberBandPS.cpp)
add_library(rubberBandStretcher STATIC rubberBandStretcher.cpp)
add_library(rubberBandStretcherBuf STATIC rubberBandStretcherBuf.cpp)
target_include_directories(rubberBandPS PUBLIC ${RUBBERBAND_SOURCE_DIR})
target_include_directories(rubberBandStretcher PUBLIC ${RUBBERBAND_SOURCE_DIR})
target_include_directories(rubberBandStretcherBuf PUBLIC ${RUBBERBAND_SOURCE_DIR})
set_target_properties(rubberband_lib PROPERTIES POSITION_INDEPENDENT_CODE ON)
set_target_properties(rubberBandPS PROPERTIES POSITION_INDEPENDENT_CODE ON)
set_target_properties(rubberBandStretcher PROPERTIES POSITION_INDEPENDENT_CODE ON)
set_target_properties(rubberBandStretcherBuf PROPERTIES POSITION_INDEPENDENT_CODE ON)
target_link_libraries(rubberband PRIVATE 
    rubberBandPS 
    rubberBandStretcher
    rubberBandStretcherBuf
)
target_link_libraries(rubberBandPS PRIVATE rubberband_lib)
target_link_libraries(rubberBandStretcher PRIVATE rubberband_lib)
target_link_libraries(rubberBandStretcherBuf PRIVATE rubberband_lib)

if(SUPERNOVA)
    add_library(rubberband_supernova MODULE rubberband.cpp)
    target_link_libraries(rubberband_supernova PRIVATE 
        rubberBandPS 
        rubberBandStretcher
        rubberBandStretcherBuf
    )
    set_property(TARGET rubberband_supernova
                 PROPERTY COMPILE_DEFINITIONS SUPERNOVA)
endif()

include(CheckIPOSupported)
check_ipo_supported(RESULT ipo_ok)
if(ipo_ok)
    set_target_properties(
        rubberband_lib rubberband rubberband_supernova 
        PROPERTIES INTERPROCEDURAL_OPTIMIZATION_RELEASE ON
    )
endif()