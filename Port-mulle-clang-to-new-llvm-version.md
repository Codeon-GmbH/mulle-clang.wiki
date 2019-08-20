The key to porting is the `bin/migrate-to-next-release` script which squashes the current branch and applies it
to the new llvm version.

## Steps taken to port from llvm 8.0 to llvm 9.0 (IN PROGRESS)

### Checkout mulle-clang 8.0

Check out the current version `mulle_objclang_80`. This will be the base to convert to `mulle_objclang_90`. In anticipation of that, we name the project directory already `mulle-clang-90`:

```
mkdir -p mulle-clang-90/src
cd mulle-clang-90
git clone -b mulle_objclang_80 \
          https://github.com/Codeon-GmbH/mulle-clang \
          src/mulle-clang
```

Add the git remote **llvm** to be able to fetch new stuff from llvm.org (via github):

```
cd src/mulle-clang
git remote add llvm https://github.com/llvm-mirror/clang.git
```

### Edit version values hardcoded in scripts

Edit `src/mulle-clang/bin/migrate-to-next-release` to newer values:

```
OLD_LLVM_BRANCH="release_80"
OLD_MULLE_DEV_BRANCH="mulle_objclang_80"
NEW_LLVM_BRANCH="release_90
NEW_MULLE_DEV_BRANCH="mulle_objclang_90"
```

Edit `src/mulle-clang/bin/install-mulle-clang` to new version values. If you want to 
build with a release candidate of **llvm**, uncomment the `LLVM_RC` line and set 
the proper number:

```
MULLE_CLANG_VERSION="9.0.0.0"
MULLE_LLDB_VERSION="9.0.0.0"
LLVM_VERSION="9.0.0"
```

To keep these script changes we create a temporary branch `mulle_objclang_80_90` in `src/mulle-clang`:

```
# cd src/mulle-clang
git checkout -b mulle_objclang_80_90 
git add -u
git commit -m "new version numbers for 9.0.0"
```

### Check that the runtime load version is correct

Look into `lib/CodeGen/CGObjCMulleRuntime.cpp` and possibly change:

```
#define COMPATIBLE_MULLE_OBJC_RUNTIME_LOAD_VERSION  16
```

### Run migration script

Now run the script

```
./bin/migrate-to-next-release
```

If the script made it to the end without errors your're done. This is highly unlikely 
though.

### Resolve conflicts

There will probably be some conflicts. Resolve them (Hint: use **Visual Studio Code**)
by searching for '>>>>>>' and fixing the problem.

```
./bin/migrate-to-next-release continue
```

When you think that it looks good, do a first commit:

```
git commit
```

You should be on branch `mulle_objclang_90`.


### Now check that it runs

```
cd ../..
src/mulle-clang/bin/install-mulle-clang --no-lldb --separate
```

Use it to run test cases in `mulle-objc-runtime` with `mulle-sde test`.

Also check that it runs in debug mode:

```
rm -rf build/mulle-clang.d
src/mulle-clang/bin/install-mulle-clang --no-lldb --separate --clang-debug
```


## Tips

### Fixing compile errors

To catch recurring compile errors, do not rebuild in parallel:

```
src/mulle-clang/bin/install-mulle-clang -v --no-lldb --separate --no-warn --no-parallel rebuild
```

or go into the `mulle-clang-80/*/build` directory and `ninja install`

