Guide to release RubyCocoa.

## testing

Run tests with `rake` on some environments.

- latest and older versions of OS X
- built-in OS X ruby (OS X 10.9 has ruby-2.0 and ruby-1.8)

Build and run some samples/ applications.

## update documents

Edit below files.

- NEWS, NEWS.ja
- doc/index.md

Run `rake doc`.

    $ rake doc # generate documents under doc/rubycocoa.github.io

## generate release file

Generate disk image (.dmg) contains installer package (.pkg).

    $ /usr/bin/ruby install.rb package --sign="Developer ID Installer: Your Name" --config-file=10.10-ruby2.0

Note: You can get "Developer ID Installer" certification via Xcode.

