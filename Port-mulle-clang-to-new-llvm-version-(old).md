MEMO: DOES NOT WORK OUT OF THE BOX, SINCE LLVM MIGRATED TO A MONO-REPO

The key to porting is the `bin/migrate-to-next-release` script which squashes the current branch and applies it
to the new llvm version. 

## Steps taken to port from llvm 9.0 to llvm 10.0 (IN PROGRESS)

### Checkout mulle-clang 9.0

Check out the current version `mulle_objclang_90`. This will be the base to convert to `mulle_objclang_100`. In anticipation of that, we name the project directory already `mulle-clang-100`:

```
mkdir -p mulle-clang-100/src
cd mulle-clang-100
git clone -b mulle_objclang_90 \
          https://github.com/Codeon-GmbH/mulle-clang \
          src/mulle-clang
```

### Edit version values hardcoded in scripts

Edit `src/mulle-clang/bin/migrate-to-next-release` to newer values:

```
OLD_LLVM_BRANCH="release_90"
OLD_MULLE_DEV_BRANCH="mulle_objclang_100"
NEW_LLVM_BRANCH="release_100
NEW_MULLE_DEV_BRANCH="mulle_objclang_100"
```

Edit `src/mulle-clang/bin/install-mulle-clang` to new version values. If you want to 
build with a release candidate of **llvm**, uncomment the `LLVM_RC` line and set 
the proper number:

```
MULLE_CLANG_VERSION="10.0.0.0"
MULLE_LLDB_VERSION="10.0.0.0"
LLVM_VERSION="10.0.0"
```

To keep these script changes we create a temporary branch `mulle_objclang_90_100` in `src/mulle-clang`:

```
# cd src/mulle-clang
git checkout -b mulle_objclang_90_100 
git add -u
git commit -m "new version numbers for 10.0.0"
```

### Check that the runtime load version is correct

Look into `lib/CodeGen/CGObjCMulleRuntime.cpp` and possibly change this (look into the runtime header to make sure, this value does not necessarily reflect the mulle-objc version)

```
#define COMPATIBLE_MULLE_OBJC_RUNTIME_LOAD_VERSION  16
```

### Run migration script

Now run the script

```
./bin/migrate-to-next-release
```

If the script made it to the end without errors you are done. This is highly unlikely 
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

You should be on branch `mulle_objclang_100`.


### Now check that it runs

```
cd ../..
src/mulle-clang/bin/install-mulle-clang --no-lldb --separate --no-compiler-rt
```

Use it to run test cases in `mulle-objc-runtime` and `MulleObjC` with `mulle-sde test`.

Also check that it runs in debug mode:

```
rm -rf build/mulle-clang.d
src/mulle-clang/bin/install-mulle-clang --no-lldb --separate --clang-debug --no-compiler-rt
```


## Tips

### Fixing compile errors

To catch recurring compile errors, do not rebuild in parallel:

```
src/mulle-clang/bin/install-mulle-clang -v --no-lldb --separate --no-warn --no-parallel rebuild
```

or go into the `mulle-clang-100/*/build` directory and `ninja install`

