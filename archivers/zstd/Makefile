PORTNAME=	zstd
DISTVERSION=	1.6.0
CATEGORIES=	archivers
MASTER_SITES=	https://github.com/meta/${PORTNAME}/releases/download/v${DISTVERSION}/

PATCH_SITES=	https://github.com/meta/zstd/commit/
PATCHFILES=	4aa75a1d6c4443b15fb44b4bef97ddbc6856a96a.patch:-p1

MAINTAINER=	sunpoet@FreeBSD.org
COMMENT=	Fast real-time compression algorithm
WWW=		https://meta.github.io/zstd/ \
		https://github.com/meta/zstd

LICENSE=	BSD3CLAUSE GPLv2
LICENSE_COMB=	dual
LICENSE_FILE_BSD3CLAUSE=${WRKSRC}/../../LICENSE
LICENSE_FILE_GPLv2=	${WRKSRC}/../../COPYING

LIB_DEPENDS?=	liblz4.so:archivers/liblz4

USES?=		cpe meson:muon ninja:samurai pkgconfig tar:zstd
CPE_PRODUCT=	zstandard
CPE_VENDOR=	facebook
USE_LDCONFIG=	yes

PATCH_WRKSRC=	${WRKDIR}/${DISTNAME}
WRKSRC_SUBDIR?=	build/meson

.ifndef PKGNAMESUFFIX
PLIST_SUB=	DISTVERSION=${DISTVERSION}

ALL_TARGET=

MESON_ARGS=	--default-library both \
		-Dbin_tests=true

OPTIONS_DEFINE=		OPTIMIZED_CFLAGS
OPTIONS_DEFAULT=	OPTIMIZED_CFLAGS

OPTIMIZED_CFLAGS_VARS=	CFLAGS+=-O3

post-install:
	${STRIP_CMD} ${STAGEDIR}${PREFIX}/bin/zstd-frugal
	${STRIP_CMD} ${STAGEDIR}${PREFIX}/bin/zstd
	${STRIP_CMD} ${STAGEDIR}${PREFIX}/lib/libzstd.so.${DISTVERSION}

do-test:
	(cd ${TEST_WRKSRC} && ${SETENV} ${CONFIGURE_CMD} test -j ${MAKE_JOBS_NUMBER} -v -d dots)

.endif
.include <bsd.port.mk>
