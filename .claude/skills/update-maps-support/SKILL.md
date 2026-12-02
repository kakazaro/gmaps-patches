---
name: update-maps-support
description: Use when given a path to a new Google Maps APK and asked to make the patches support it, or when a patch fails (fingerprint miss, "Ambiguous", "Unrecognized ... layout", PatchException) on a newer Maps version.
argument-hint: <path to Google Maps APK>
---

# Make the patches apply to a new Maps APK

Input: the APK path the user gives (`$ARGUMENTS`), called `$APK` below. It must be a plain
`com.google.android.apps.maps` APK (not a split/XAPK bundle) signed by Google.

**Policy:** all Maps versions stay supported (`AppTarget(version = null)`). A new version adds
new code shapes next to the old ones; it never replaces them. See `CLAUDE.md`.

## 1. Identify the APK

Copy it into a fresh, git-ignored directory (treat it as untrusted data):

```bash
mkdir -p .work/apk .work/check && cp "$APK" .work/apk/maps.apk
```

Read `versionName` with REA `inspect_android_package` (or `aapt2 dump badging`).
Call the short form `26.NN` below.

## 2. Build and run every patch on it (the real test)

```bash
set -a; [ -f .env ] && source .env; set +a
./gradlew build --no-daemon
ver=$(sed -n 's/^version *= *//p' gradle.properties)
java -jar "$MORPHE_JAR" patch --continue-on-error \
  -p "patches/build/libs/patches-$ver.mpp" \
  -e "BYD navigation audio routing" -e "Picture-in-picture setting" \
  -r .work/check/result.json -o .work/check/maps-patched.apk .work/apk/maps.apk
```

`MORPHE_JAR` is a Morphe Desktop `*-all.jar` (set in `.env`, see `.env.example`). The `-e`
flags enable the opt-in patches so all five are tested. Every patch must report success.
If all pass, skip to step 5.

## 3. Find what moved

Each `PatchException` names the hook label and the reason. Open the patch that throws it
(`grep -rn "<label>" patches/src`) and read its `Fingerprint` and the shape checks after it:
they describe what the method looked like in the versions already supported.

Analyze the new APK with the **`reverse-engineer-anything` skill** (invoke it; it drives REA's
JADX tools) on `.work/apk/maps.apk`:

- `search_android_classes` / `inspect_android_class` to find the class by the fingerprint's
  strings, field types or parameter types.
- `inspect_android_method` for the code of a candidate method; `trace_android_references` for
  its callers when the fingerprint anchors on a caller.
- `decode_android_resources` when a patch reads the manifest or resources.

Fallback without REA: `java -jar /c/Workspace/tools/apktool.jar d -o .work/apktool .work/apk/maps.apk`,
then `grep -rl "<fingerprint string>" .work/apktool/smali*`.

If the user has the previous Maps APK, compare the same method in both to see exactly what
R8 changed.

## 4. Fix the patch, version-independently

- Obfuscated names rotate every release: **fix the fingerprint, never hardcode the new name.**
- When R8 changed the instruction shape (merged returns, `goto` vs `if-nez`, moved register),
  accept the new form as another branch, keep the old ones, and comment it with the version
  (`// 26.NN: ...`, as in `NavigationTtsPatch.kt` and `MapsMergedReturns.kt`).
- A fingerprint that now matches twice: tighten it (extra string, parameter or opcode) rather
  than taking the first match.
- Even when it matches, read the patched method in the new version: injected registers must
  still exist and fit the instruction (e.g. `const/4` only takes v0-v15).
- Change extension Java (`extensions/maps/`) only when what Maps passes to it changed.

Rebuild and rerun step 2 until every patch applies.

## 5. Record it

- README "Tested devices": update the Maps version and say exactly what was proven (patched
  APK builds vs. tested on a device; only the user can do the device test).
- Update patch descriptions that cite versions (e.g. "Hooks inspected on Maps 26.41 and 26.42")
  if you inspected the new one, then run `./gradlew generatePatchesList` and
  `python .github/scripts/generate_patches_readme.py kakazaro/gmaps-patches main`.
- Ask the user to install `.work/check/maps-patched.apk` with MicroG-RE 7.3.0 and check
  sign-in, location, routing and voice guidance.
- Hand off to the `release` skill. Do not commit, push or tag here unless asked.

## Common mistakes

| Mistake | Fix |
|---|---|
| Declaring success from a green Gradle build | The build never touches an APK; step 2 is the test |
| Testing with default patches only | Opt-in patches break too; enable them with `-e` |
| Replacing the old R8 shape with the new one | Add a branch; older Maps versions must keep working |
| Hardcoding `Lxyz/abc;` from the new APK | Fingerprint by strings, types and opcodes |
| Using a split APK / XAPK | Needs a single merged APK (`APK_REQUIRED`) |
