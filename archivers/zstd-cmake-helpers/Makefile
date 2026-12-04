PKGNAMESUFFIX=	-cmake-helpers

COMMENT=	CMake helper files for (lib)zstd
MASTERDIR=	${.CURDIR}/../zstd

LIB_DEPENDS=	
RUN_DEPENDS=	zstd:archivers/zstd

USES=		cmake cpe pkgconfig tar:zst

WRKSRC_SUBDIR=	build/cmake

# Don't import plist from archivers/zstd
PLIST=		${.CURDIR}/pkg-plist

CMAKE_OFF=	ZSTD_BUILD_PROGRAMS
CMAKE_ON=	ZSTD_LZ4_SUPPORT \
		ZSTD_LZMA_SUPPORT

post-install:
	${RM} -r ${STAGEDIR}${PREFIX}/include
	${RM} -r ${STAGEDIR}${PREFIX}/lib/*.a
	${RM} -r ${STAGEDIR}${PREFIX}/lib/*.so*
	${RM} -r ${STAGEDIR}${PREFIX}/libdata
	${RM} -r ${STAGEDIR}${PREFIX}/share/man/man1/*.1

.include "${MASTERDIR}/Makefile"
