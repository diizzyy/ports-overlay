PORTNAME=	libzen
DISTVERSION=	0.4.42
CATEGORIES=	multimedia
MASTER_SITES=	https://mediaarea.net/download/source/${PORTNAME}/${DISTVERSION}/
DISTNAME=	${PORTNAME}_${DISTVERSION}

MAINTAINER=	sunpoet@FreeBSD.org
COMMENT=	ZenLib used by MediaInfo and its library
WWW=		https://mediaarea.net/en/MediaInfo \
		https://github.com/MediaArea/ZenLib

LICENSE=	ZLIB
LICENSE_FILE=	${WRKSRC}/../../License.txt

USES=		cmake compiler:c++23-lang dos2unix pathfix pkgconfig tar:xz
DOS2UNIX_GLOB=	*.c *.cmake.in *.cpp *.h *.pc.in *.txt
DOS2UNIX_WRKSRC=${WRKDIR}/ZenLib
USE_LDCONFIG=	yes

WRKSRC=		${WRKDIR}/ZenLib
WRKSRC_SUBDIR=	Project/CMake

CMAKE_ARGS=	-DCMAKE_CXX_STANDARD=23

post-patch:
	@${REINPLACE_CMD} -e '/^Libs_Static/d' ${PATCH_WRKSRC}/libzen.pc.in

.include <bsd.port.mk>
