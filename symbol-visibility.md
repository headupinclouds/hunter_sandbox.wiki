Useful links and bits:

http://stackoverflow.com/q/2088409/5724090

```
INCLUDE(CheckCCompilerFlag)
CHECK_C_COMPILER_FLAG("-Wl,-dead_strip" FLAG_dead_strip)
IF(NOT FLAG_dead_strip)
	SET(CMAKE_SHARED_LIBRARY_LINK_C_FLAGS "-Wl,--gc-sections")
ELSE()
	SET(CMAKE_SHARED_LIBRARY_LINK_C_FLAGS "-Wl,-dead_strip")
ENDIF()
```