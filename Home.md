# Welcome to the delicious-tools wiki!

Some tools to recover my delicious book marks.

There are a number of bugs in this code. Both in makeDict and makeTaglist

In particular, makeDict assumes a regularity of entry that does not exist. In cases with a missing description, it makes errors. Also in a number of cases, the first word in the anchor texxt/title is omitted.

See also https://davelevy.info/wiki/delicious-linkrolls/