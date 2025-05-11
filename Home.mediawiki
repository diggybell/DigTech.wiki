= DigTech Tools for PHP =

== Introduction ==
These tools are intended to streamline the development of applications that manipulate databases, provide REST APIs,
or need other general application services such as logging or configuration management.

== Getting Started ==
All you need to do to begin using DigTech is to modify your include_path to the ./lib directory under the DigTech install
and create your INI file in /etc. Each source file that will use DigTech should have these two files included as shown
below.

```
<?php

include_once('autoload.php');
include_once('autoconfig.php');
```
