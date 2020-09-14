

```R
> dir <- file.path("some", "path")
> bla <- file.path("some", "directory")
> files <- c("file1.R", "file2.exe")
> file.path(dir, bla, files)
[1] "some/path/some/directory/file1.R"   "some/path/some/directory/file2.exe"

```


