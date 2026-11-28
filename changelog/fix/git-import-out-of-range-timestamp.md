Importing a Git commit whose author or committer time is too large to fit in
milliseconds no longer panics in debug builds or reads back as a negative
timestamp. [#10797](https://github.com/jj-vcs/jj/issues/10797)
