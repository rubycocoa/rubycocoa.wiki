Guide to development RubyCocoa.framework.

## file layouts

source tree of RubyCocoa.

    frameworks/src/  # RubyCocoa.framework core resources
        objc/        # objc .m
        ruby/        # ruby .rb
    lib/osx/         # .rb libralies requires from command line ruby
    ext/rubycocoa/   # ruby extension "rubycocoa.bundle"

## build and test

use rake:

     $ rake
         :
     417 tests, 3618 assertions, 0 failures, 0 errors, 0 pendings, 0 omissions, 0 notifications
     100% passed
     
     144.39 tests/s, 1252.74 assertions/s
     <--- tests
     ---> framework
     <--- framework
     install.rb: test done.
     $ RUBY=/opt/local/ruby2.2 rake # use specified version of ruby

use install.rb:

     $ ruby install.rb config
     $ ruby install.rb setup
     $ ruby install.rb test
     $ ruby install.rb test TESTS="--testcase=TC_PassByRef" # pass test-unit options via "TESTS"
