This wiki describe how to build and update the debian package for Ampache.

If you're looking for the general Ampache repository or user documentation, please see https://github.com/ampache/ampache

# General

```bash
apt-get install git
git clone https://github.com/ampache/ampache-debian.git
cd ampache-debian
```

# Rebuild latest debian package

```bash
apt-get install debhelper xz-utils po-debconf apache2-dev ucf dh-linktree libjs-jquery libjs-jquery-jplayer libjs-jquery-cookie libjs-jquery-ui php-gettext libphp-phpmailer ttf-freefont php-getid3 php-openid  git-pbuilder git-buildpackage
./debian/create_package.sh
```
Generated .deb files are created in ../build/ directory.

# Update upstream to latest Ampache release
 * Update upstream code
```bash
git checkout upstream
git remote add ampache https://github.com/ampache/ampache
git pull ampache master
git tag upstream/3.x.x
```

 * Rebase master from upstream code
```bash
git checkout master
git rebase upstream
```

 * Edit control and changelog with correct information and versions
```bash
vi debian/control
vi debian/changelog
git commit -a -m "Update upstream version"
```