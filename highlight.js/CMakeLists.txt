include(../cmake/CMakeRC.cmake)

CMRC_Add_Resource_Library(
  mdview-resources
  ALIAS
    mdview::rc
  NAMESPACE
    mdview::rc
  ./default.css
  ./dark.css
  ./highlight.js
)
