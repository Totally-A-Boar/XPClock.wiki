# What is the difference between the two versions
The only practical difference is it's runtime dependencies. The SelfContained version statically links the C Runtime library. This is useful for older platforms and user's who don't have the C Runtime Redistributable installed, however, it does result in a slightly larger binary.

# Final verdict
If you need the application to run independently of runtime dependencies and don't care about the size, get the SelfContained version. If not, download the Dynamic version. It also ships with the VCRedist for Windows XP SP2 platforms, so if you need the redistributable then you have it. 