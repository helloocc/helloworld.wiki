```
%define _prefix /usr/local
%define debug_package %{nil}

Name:           git
Version:        2.24.1
Release:        1%{?dist}
Summary:        Git RPM Package
License:        GNU GENERAL PUBLIC LICENSE
URL:            https://github.com/git/git
Source0:        %{name}-%{version}.tar.gz
BuildRoot:      %{_tmppath}/%{name}-%{version}-%{release}-root-%(%{__id_u} -n)

BuildRequires: curl-devel
BuildRequires: expat-devel
BuildRequires: gcc
BuildRequires: gettext-devel
BuildRequires: openssl-devel
BuildRequires: zlib-devel
Requires: perl-ExtUtils-MakeMaker

%description

%prep
%setup -q

%build
make
%configure

%install
make install DESTDIR=%{buildroot}


%files
%defattr(-,root,root,-)
%{_prefix}/*
%doc

%changelog
```