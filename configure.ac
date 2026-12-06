# SPDX-License-Identifier: GPL-3.0-or-later
# SPDX-FileCopyrightText: 2026 The Orange authors
AC_PREREQ([2.71])
AC_INIT([orange], [0.0.1],
  [https://github.com/mb6ockatf/orange/issues], [orange],
  [https://github.com/mb6ockatf/orange])
AC_CONFIG_SRCDIR([lib/version.cpp])
AC_CONFIG_AUX_DIR([build-aux])
AC_CONFIG_MACRO_DIRS([m4])
AC_REQUIRE_AUX_FILE([tap-driver.sh])
AM_INIT_AUTOMAKE([1.16 gnits subdir-objects dist-xz -Wall -Werror])
AM_SILENT_RULES([yes])
AC_PROG_CXX
ORANGE_CXX23
AM_PROG_AR
LT_INIT([disable-static])
PKG_PROG_PKG_CONFIG
AC_ARG_ENABLE([server],
  [AS_HELP_STRING([--disable-server], [do not build oranged])],
  [], [enable_server=yes])
AC_ARG_ENABLE([client],
  [AS_HELP_STRING([--disable-client], [do not build orange-agent and orange-cli])],
  [], [enable_client=yes])
AS_IF([test "x$enable_server$enable_client" = xnono],
  [AC_MSG_ERROR([nothing to build: both the server and the client are disabled])])
AM_CONDITIONAL([ENABLE_SERVER], [test "x$enable_server" = xyes])
AM_CONDITIONAL([ENABLE_CLIENT], [test "x$enable_client" = xyes])
dnl Minimum versions are listed in doc/adr/0007-dependencies.md.
dnl Keep the two in sync: change both in the same commit.
PKG_CHECK_MODULES([EXPAT], [expat >= 2.5.0])
PKG_CHECK_MODULES([OPENSSL], [openssl >= 3.5.0])
PKG_CHECK_MODULES([SQLITE3], [sqlite3 >= 3.40.0])
AS_IF([test "x$enable_client" = xyes],
  [PKG_CHECK_MODULES([LIBSECRET], [libsecret-1 >= 0.21])])
AC_LANG_PUSH([C++])
AC_CHECK_HEADER([asio.hpp], [],
  [AC_MSG_ERROR([standalone asio (asio.hpp) is required; on Debian install libasio-dev])])
dnl ASIO_VERSION is major * 100000 + minor * 100 + patch, so 1.30.0 is 103000.
AC_MSG_CHECKING([whether standalone asio is at least 1.30.0])
AC_COMPILE_IFELSE(
  [AC_LANG_PROGRAM([[#include <asio.hpp>
#if ASIO_VERSION < 103000
# error asio is older than 1.30.0
#endif]], [[]])],
  [AC_MSG_RESULT([yes])],
  [AC_MSG_RESULT([no])
   AC_MSG_ERROR([standalone asio 1.30.0 or newer is required])])
AC_LANG_POP([C++])
PKG_CHECK_MODULES([CATCH2], [catch2-with-main >= 3.3.0],
  [have_catch2=yes],
  [have_catch2=no
   AC_MSG_WARN([Catch2 3.3 or newer not found: unit tests will not be built])])
AM_CONDITIONAL([HAVE_CATCH2], [test "x$have_catch2" = xyes])
dnl PostgreSQL is optional (0007). SQLite stays the default storage backend.
AC_ARG_ENABLE([postgresql],
  [AS_HELP_STRING([--enable-postgresql],
    [build the PostgreSQL storage backend (needs libpq)])],
  [], [enable_postgresql=no])
AS_IF([test "x$enable_postgresql" = xyes],
  [PKG_CHECK_MODULES([LIBPQ], [libpq >= 14.0])
   AC_DEFINE([ORANGE_WITH_POSTGRESQL], [1],
     [Define to 1 if the PostgreSQL storage backend is built.])])
AM_CONDITIONAL([ENABLE_POSTGRESQL], [test "x$enable_postgresql" = xyes])
ORANGE_WARNINGS
AC_ARG_ENABLE([werror],
  [AS_HELP_STRING([--enable-werror], [treat compiler warnings as errors])],
  [], [enable_werror=no])
AS_IF([test "x$enable_werror" = xyes],
  [WARN_CXXFLAGS="$WARN_CXXFLAGS -Werror"])
AC_ARG_ENABLE([sanitizers],
  [AS_HELP_STRING([--enable-sanitizers],
    [build with AddressSanitizer and UndefinedBehaviorSanitizer])],
  [], [enable_sanitizers=no])
SANITIZER_FLAGS=
AS_IF([test "x$enable_sanitizers" = xyes],
  [SANITIZER_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer"])
AC_SUBST([SANITIZER_FLAGS])
AC_CONFIG_HEADERS([config.h])
AC_CONFIG_FILES([Makefile lib/liborange.pc])
AC_OUTPUT

AC_MSG_NOTICE([

  $PACKAGE_NAME $PACKAGE_VERSION

  C++ compiler:  $CXX
  warnings:      $WARN_CXXFLAGS
  sanitizers:    $enable_sanitizers
  server:        $enable_server
  client:        $enable_client
  postgresql:    $enable_postgresql
  unit tests:    $have_catch2
])
