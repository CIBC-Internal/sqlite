cmake_minimum_required(VERSION 3.16)
project(SQLite LANGUAGES C)

# Enable column metadata (same as original)
add_definitions(-DSQLITE_ENABLE_COLUMN_METADATA)

# Source files
set(SQLITE_SRCS
  sqlite3.c
  sqlite3.h
  sqlite3ext.h
)

# Build the library
add_library(sqlite STATIC ${SQLITE_SRCS})

# Ensure PIC for static builds
set_target_properties(sqlite PROPERTIES POSITION_INDEPENDENT_CODE ON)

# Public include directory
target_include_directories(sqlite PUBLIC
  ${CMAKE_CURRENT_SOURCE_DIR}
)

# Install headers
install(FILES sqlite3.h sqlite3ext.h
  DESTINATION include/sqlite
)

# Install library
install(TARGETS sqlite
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION bin
)
