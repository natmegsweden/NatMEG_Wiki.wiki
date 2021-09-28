# r-stan problems
<u>Problem</u>: issues installing rstan-dependencies

<u>Solution</u>: Set static download of V8 library

In R:
> Sys.setenv(DOWNLOAD_STATIC_LIBV8=1)

> install.packages("V8")