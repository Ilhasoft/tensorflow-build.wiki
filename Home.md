Welcome to the tensorflow-build wiki!

## Compiling tensorflow 1.13.2 with AVX512 instruction

Apparently, it is not possible to do that without a patch as discussed here: https://github.com/tensorflow/tensorflow/issues/24905.

Because of that, I'm planning to build a 1.14.0 version and benchmark it agains the other versions.