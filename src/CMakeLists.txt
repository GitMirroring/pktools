###############################################################################
# set file locations
set(BASE_SRC_DIR base)
set(ALGOR_SRC_DIR algorithms)
set(FILECLASS_SRC_DIR fileclasses)
set(IMGCLASS_SRC_DIR imageclasses)
set(LASCLASS_SRC_DIR lasclasses)
set(APP_SRC_DIR apps)

set(BASE_H
	${BASE_SRC_DIR}/IndexValue.h
	${BASE_SRC_DIR}/Optionpk.h
	${BASE_SRC_DIR}/PosValue.h
	${BASE_SRC_DIR}/Vector2d.h
	${BASE_SRC_DIR}/Vector2d.cc
	)

set(ALGOR_H
	${ALGOR_SRC_DIR}/ConfusionMatrix.h
	${ALGOR_SRC_DIR}/CostFactory.h
	${ALGOR_SRC_DIR}/CostFactorySVM.h
	${ALGOR_SRC_DIR}/Egcs.h
	${ALGOR_SRC_DIR}/FeatureSelector.h
	${ALGOR_SRC_DIR}/Filter.h
	${ALGOR_SRC_DIR}/Filter2d.h
	${ALGOR_SRC_DIR}/ImgRegression.h
	${ALGOR_SRC_DIR}/StatFactory.h
	${ALGOR_SRC_DIR}/myfann_cpp.h
	${ALGOR_SRC_DIR}/svm.h
	)

set(ALGOR_CC
	${ALGOR_SRC_DIR}/ConfusionMatrix.cc
	${ALGOR_SRC_DIR}/CostFactorySVM.cc
	${ALGOR_SRC_DIR}/CostFactorySVM.h
	${ALGOR_SRC_DIR}/Egcs.cc
	${ALGOR_SRC_DIR}/Filter.cc
	${ALGOR_SRC_DIR}/Filter2d.cc
	${ALGOR_SRC_DIR}/ImgRegression.cc
	${ALGOR_SRC_DIR}/svm.cpp
	)

set(FILECLASS_H
	${FILECLASS_SRC_DIR}/FileReaderAscii.h
	)

set(FILECLASS_CC
	${FILECLASS_SRC_DIR}/FileReaderAscii.cc
	)

set(IMGCLASS_H
	${IMGCLASS_SRC_DIR}/ImgRasterGdal.h
	${IMGCLASS_SRC_DIR}/ImgCollection.h
	${IMGCLASS_SRC_DIR}/ImgReaderOgr.h
	${IMGCLASS_SRC_DIR}/ImgWriterOgr.h
	)

set(IMGCLASS_CC
	${IMGCLASS_SRC_DIR}/ImgRasterGdal.cc
	${IMGCLASS_SRC_DIR}/ImgCollection.cc
	${IMGCLASS_SRC_DIR}/ImgReaderOgr.cc
	${IMGCLASS_SRC_DIR}/ImgWriterOgr.cc
	${IMGCLASS_SRC_DIR}/pkcomposite_lib.cc
	${IMGCLASS_SRC_DIR}/pkcrop_lib.cc
	${IMGCLASS_SRC_DIR}/pkextractogr_lib.cc
	${IMGCLASS_SRC_DIR}/pkextractimg_lib.cc
	${IMGCLASS_SRC_DIR}/pkstatprofile_lib.cc
	${IMGCLASS_SRC_DIR}/pkfilter_lib.cc
	${IMGCLASS_SRC_DIR}/pksvm_lib.cc
	${IMGCLASS_SRC_DIR}/pkann_lib.cc
	${IMGCLASS_SRC_DIR}/pkdiff_lib.cc
	${IMGCLASS_SRC_DIR}/pkvalidate_lib.cc
	${IMGCLASS_SRC_DIR}/pkdumpimg_lib.cc
	${IMGCLASS_SRC_DIR}/pkreclass_lib.cc
	${IMGCLASS_SRC_DIR}/pksetmask_lib.cc
	${IMGCLASS_SRC_DIR}/pkgetmask_lib.cc
	)

set(LASCLASS_H
	${LASCLASS_SRC_DIR}/FileReaderLas.h
	)

set(LASCLASS_CC
	${LASCLASS_SRC_DIR}/FileReaderLas.cc
	)

set(APP_H
	${APP_SRC_DIR}/AppFactory.h
	)

###############################################################################

###############################################################################
# Group source files for IDE source explorers
source_group("CMake Files" FILES CMakeLists.txt)
source_group("src_base" FILES ${BASE_H})
source_group("src_algor" FILES ${ALGOR_H} ${ALGOR_CC})
source_group("src_fileclass" FILES ${FILECLASS_H} ${FILECLASS_CC})
source_group("src_imgclass" FILES ${IMGCLASS_H} ${IMGCLASS_CC})
source_group("src_lasclass" FILES ${LASCLASS_H} ${LASCLASS_CC})
###############################################################################

###############################################################################
# Build and link library


if (BUILD_WITH_LIBLAS)
  add_library( ${PKTOOLS_LIB_NAME} ${LASCLASS_H} ${LASCLASS_CC} ${IMGCLASS_H} ${IMGCLASS_CC} ${ALGOR_H} ${ALGOR_CC} ${FILECLASS_CC} ${FILECLASS_H} ${BASE_H} ${BASE_CC})
else(BUILD_WITH_LIBLAS)
  add_library( ${PKTOOLS_LIB_NAME} ${IMGCLASS_H} ${IMGCLASS_CC} ${ALGOR_H} ${ALGOR_CC} ${FILECLASS_CC} ${FILECLASS_H} ${BASE_H} ${BASE_CC})
endif(BUILD_WITH_LIBLAS)

target_link_libraries(${PKTOOLS_LIB_NAME} ${GDAL_LIBRARIES} ${GSL_LIBRARIES} ${FANN_LIBRARIES})
if (BUILD_WITH_LIBLAS)
  target_link_libraries(${PKTOOLS_LIB_NAME} ${LIBLAS_LIBRARIES} ${BOOST_LIBRARIES})
endif(BUILD_WITH_LIBLAS)


###############################################################################
SET(PKTOOLS_LIBRARIES ${PKTOOLS_LIB_NAME})
###############################################################################
# Set target properties
SET_TARGET_PROPERTIES(${PKTOOLS_LIB_NAME}
  PROPERTIES
  SOVERSION ${PKTOOLS_LIB_SOVERSION}
  VERSION ${PKTOOLS_LIB_VERSION}
)
###############################################################################

########## INSTALL ##########
INSTALL (TARGETS ${PKTOOLS_LIB_NAME}
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  )
###############################################################################

###############################################################################
# Installation
# install (TARGETS ${PKTOOLS_BASE_LIB_NAME} ${PKTOOLS_IMAGECLASSES_LIB_NAME} ${PKTOOLS_ALGORITHMS_LIB_NAME} ${PKTOOLS_FILECLASSES_LIB_NAME} DESTINATION lib)
INSTALL (FILES ${BASE_H} DESTINATION ${PROJECT_INCLUDE_DIR}/base)
INSTALL (FILES ${IMGCLASS_H} DESTINATION ${PROJECT_INCLUDE_DIR}/imageclasses)
INSTALL (FILES ${ALGOR_H} DESTINATION ${PROJECT_INCLUDE_DIR}/algorithms)
INSTALL (FILES ${FILECLASS_H} DESTINATION ${PROJECT_INCLUDE_DIR}/fileclasses)
INSTALL (FILES ${APP_H} DESTINATION ${PROJECT_INCLUDE_DIR}/apps)

if (BUILD_WITH_LIBLAS)
  INSTALL (FILES ${LASCLASS_H} DESTINATION ${PROJECT_INCLUDE_DIR}/lasclasses)
endif(BUILD_WITH_LIBLAS)

###############################################################################
