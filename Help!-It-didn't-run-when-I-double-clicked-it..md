# How to fix
This probably means it is trying to read something that isn't there and it's crashing. To fix this, try creating the registry key for the application. The path is: `HKLU\Software\Jamie\Clock\Settings`. If this doesn't work, create a value called `ConsoleEnabled` in the key and set it to 1.

If none of these steps worked, create an issue and I will help you fix the problem.