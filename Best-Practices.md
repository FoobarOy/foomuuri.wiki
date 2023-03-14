# Best Practices

## Configuration files

Foomuuri reads configuration files from `/etc/foomuuri/*.conf` in alphabetical
order, including all sub directories. Configuration can be written to single
or multiple files. Following is just a recommendation, not a rule:

* Simple configuration (less than 200 lines) in single
  `/etc/foomuuri/foomuuri.conf` file.
* Large configuration should be split to `/etc/foomuuri/foomuuri.conf`,
  `/etc/foomuuri/fw.conf` , `/etc/foomuuri/public.conf` etc. files.
  * `foomuuri.conf` contains everything but zone-zone sections.
  * `fw.conf` contains all xxx-fw sections (or fw-xxx).
  * `public.conf` contains all xxx-public sections (or public-xxx).
* Subdirectories can be used, for example `/etc/foomuuri/zones.d/fw.conf`.
* Very large configuration could be split to multiple `fw-public.conf` etc.
  files, containing only single zone-zone section per file.

## Zone names

* fw
* public
* home
* work
* internal
* dmz
