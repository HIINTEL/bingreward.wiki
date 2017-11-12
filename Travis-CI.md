
# Purpose:

I notice that Travis CI gives me access to OS, Linux Trusty, iOS, other build environment. Thus, it is worth the effort to try it out. I read this blog (https://blog.travis-ci.com/introducing-mac-ios-rubymotion-testing/).  And, it helped me improve my code by using code climate.  Code Climate looks for code duplication.
http://lint.travis-ci.org is the web lint website to verify the yaml.


By the way, I have added CircleCI's way but it does not support a free implementation for MacOS

### Running .travis.yml on Mac OS X (github's jpsim/LetterpressPlayer)
``` bash
language": objective-c
script": make test
```

### Running for iOS (https://github.com/dulaccc/DPMeterView/blob/master/.travis.yml)
``` bash
language: objective-c
osx_image: xcode7.1
sudo: false

before_install:
    - gem install cocoapods --no-rdoc --no-ri --no-document --quiet
    - brew update
    - brew upgrade xctool
    - cd Example && pod update && cd $TRAVIS_BUILD_DIR

script:
    # Travis comes with xctool preinstalled
    - xctool test -workspace Example/Example.xcworkspace -scheme DPMeterViewTests -sdk iphonesimulator
```

### Running .travis.yml on Linux trusty

``` bash
language: python
dist: trusty
sudo: false
cache: pip
python: 2.7

env:
  - TOXENV=py27
  - TOXENV=py34
  - TOXENV=py36

before_script:
  - pip install -r test/requirements.txt
  - cp config.xml.dist config.xml

script: nosetests -v  --processes=4 --process-timeout=200 --with-coverage --cover-package pkg --cover-package pkg/queryGenerators --cover-package test --cover-package . --cover-package pkg/queryGenerators test/*.py

after_success:
  - coverage report --omit '/home/travis/virtualenv/python2.7.13/*,mpmain.py'
```

### references for CircleCI implementation
https://www.viget.com/articles/using-junit-on-circleci-2-0-with-jest-and-eslint