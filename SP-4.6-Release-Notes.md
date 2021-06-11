# What's new in SubjectsPlus 4.6?

See complete [changelog](https://github.com/subjectsplus/SubjectsPlus/blob/master/CHANGELOG.md).

## PHP 7 Support!

SubjectsPlus is now PHP 7 ready and compatible!

## Theming support

Users may now create only the files they want a new theme to change.\
Otherwise, any pages not covered under a theme will be redirected to
a default theme page.\
[Issue #1481](https://github.com/subjectsplus/SubjectsPlus/issues/1481)\
[Pull Request](https://github.com/subjectsplus/SubjectsPlus/pull/1483)

## Improved search bar functionality

The search bar will now include and preserve the search terms.\
Searches no longer expire upon refresh or backward navigation.\
[Issue #1446](https://github.com/subjectsplus/SubjectsPlus/issues/1446)\
[Pull Request](https://github.com/subjectsplus/SubjectsPlus/pull/1489)

## Permissions update for Guides LinkChecker

Users with the _allguides_ permission may now check links for any and all\
links rather than solely the guides the user has created.\
[Issue #1469](https://github.com/subjectsplus/SubjectsPlus/issues/1469)\
[Pull Request](https://github.com/subjectsplus/SubjectsPlus/pull/1470)

## Bug Fixes

### PDO Statement error

Bug where users entering a new FAQ entry through the FAQ Pluslet resulted in a `PDOStatement Error` in `Control/Quierier.php`\
has been fixed.\
[Issue #1459](https://github.com/subjectsplus/SubjectsPlus/issues/1459)\
[Pull Request](https://github.com/subjectsplus/SubjectsPlus/pull/1472)

### Incorrect links for Guides

Bug in which guide search results included incorrect links has been fixed.\
[Issue #1447](https://github.com/subjectsplus/SubjectsPlus/issues/1447)\
[Pull Request](https://github.com/subjectsplus/SubjectsPlus/pull/1448)

### Removal of chmod usage

Unnecessary usage of chmod in `Config.php` has been removed.\
[Issue #1484](https://github.com/subjectsplus/SubjectsPlus/issues/1484)\
[Pull Request](https://github.com/subjectsplus/SubjectsPlus/pull/1485)

### Removal of deprecated calls to get_magic_quotes_gpc()

To ensure compatibility with PHP 7, deprecated calls to `get_magic_quotes_gpc()`\
have been removed.\
[Issue #1468](https://github.com/subjectsplus/SubjectsPlus/issues/1468)\
[Pull Request](https://github.com/subjectsplus/SubjectsPlus/pull/1477)

### Deprecated usage of implode() signature

To ensure compatibility with PHP 7, deprecated usage of the `implode()` signature\
have been fixed.\
[Issue #1467](https://github.com/subjectsplus/SubjectsPlus/issues/1467)\
[Pull Request](https://github.com/subjectsplus/SubjectsPlus/pull/1474)