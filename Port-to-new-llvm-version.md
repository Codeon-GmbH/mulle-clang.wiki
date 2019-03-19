The key to porting is the `bin/migrate-to-next-release` script which squashes the current branch and applies it
to the new llvm version.

## Steps taken to port from llvm 7.0 to llvm 8.0

### Checkout old mulle-clang and edit version values

Get the current version mulle-clang 7.0 and check it out. This will get converted to 8.0:
```
mkdir mulle-clang-80
cd mulle-clang-80
mkdir src
git clone -b mulle_objclang_70 https://github.com/Codeon-GmbH/mulle-clang
```
Change `bin/migrate-to-next-release` to newer values:

```
-OLD_LLVM_BRANCH="release_60"
-OLD_MULLE_DEV_BRANCH="mulle_objclang_60"
-NEW_LLVM_BRANCH="release_70"
-NEW_MULLE_DEV_BRANCH="mulle_objclang_70"
+OLD_LLVM_BRANCH="release_70"
+OLD_MULLE_DEV_BRANCH="mulle_objclang_70"
+NEW_LLVM_BRANCH="release_80"
+NEW_MULLE_DEV_BRANCH="mulle_objclang_80"
```

Edit `bin/install-mulle-clang` to new version values. If you want to check against a release candidate
of llvm, just uncomment the LLVM_RC line and set the proper number:

```
-MULLE_CLANG_VERSION="7.0.0.0"
+MULLE_CLANG_VERSION="8.0.0.0"
-MULLE_LLDB_VERSION="7.0.0.0"
+MULLE_LLDB_VERSION="8.0.0.0"
-LLVM_VERSION="7.0.0"
+LLVM_VERSION="8.0.0"
```

In the best case that's all the edits we need.

### Create a list of `@mulle-objc@` markers

We will do this once before the merge and once after, to check if any markers vanished:

```
cd src/mulle-clang
grep -ir '@mulle-objc@' --include "*.[hcm]" --include "*.td" --include "*.cpp" \
   | tee /tmp/markers-before.txt \
   | wc -l
```

### Run migration script

Ensure that the git remote **llvm** is present, and add if not:

```
git remote
git remote add llvm https://github.com/llvm-mirror/clang.git
```

There will probably be some conflicts. Try to resolve them with **Visual Studio Code**.
Search for '<<<<<'.

Now check the number of markers again.

```
cd src/mulle-clang
grep -ir '@mulle-objc@' --include "*.[hcm]" --include "*.td" --include "*.cpp" \
   | tee /tmp/markers-after.txt \
   | wc -l
diff tee /tmp/markers-after.txt tee /tmp/markers-before.txt
```

When you think that it looks good, do a first commit:

```
git commit
```

You should be on branch `mulle_objclang_80`.


### Now check that it runs
.
```
cd ../..
src/mulle-clang/bin/install-mulle-clang --no-lldb --separate
```



## Tips

### Fixing compile errors

To catch recurring compile errors, do not rebuild in parallel:

```
src/mulle-clang/bin/install-mulle-clang -v --no-lldb --separate --no-warn --no-parallel rebuild
```
