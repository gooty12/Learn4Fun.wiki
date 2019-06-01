`#!/bin/bash`
`# GNU bash, version 4.3.46`

`# 2> redirects stderr, &> redirects stderr as well as stdout`
`x=1`
`y=1`
`x=$[$x + $y]`
`read a b c`
`echo "Hello, world! to $[$a + $b] $c";`
`echo {1..10..3}`
`echo {a..e}`
`echo "$x_.$y"`


`ip=100`
`function echoInput {`
    `echo $ip`
`}`

`echoInput`

`function callEcho {`
    `ip=1090`
    `echoInput`
`}`

`callEcho`

`echo -n "A"`
`echo ":B"`

`string_a="UNIX"`
`string_b="GNU"`

`echo -n "Are $string_a and $string_b strings equal?: "`
`[ $string_a = $string_b ]`
`echo $?`

`num_a=100`
`num_b=100`

`echo -n "Is $num_a equal to $num_b ?: " `
`[[ $num_a -eq $num_b ]]`
`echo $?`


`echo $[$num_a + $num_b]`

`for word in "word1;continued word2 word3"; do`
    `echo $word`
`done`

`echo $(( 1 + 2999 ))`
`v=$(expr 1 + 2)`
`echo $v`
