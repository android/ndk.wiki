## Releases

Supported releases and pre-releases are available on this page. Canary releases
are available on [ci.android.com]. Unsupported releases can be found
[[here|Unsupported-Downloads]].

Note: canaries, betas, and release candidates should not be used for production,
but are a great way for you to find and report bugs early, before they make it
to a stable release.

Subscribe to the [android-ndk-announce@googlegroups.com] mailing list if you'd
like to be notified whenever we publish a new NDK release, including
pre-releases.

[ci.android.com]: https://ci.android.com/builds/branches/aosp-master-ndk/grid
[android-ndk-announce@googlegroups.com]:
  https://groups.google.com/g/android-ndk-announce

### NDK r30 (2026 LTS)

[[Supported|NDK-Release-Process]] until NDK r32 is released

[[Changelog|Changelog-r30]]

```gradle
android {
    ndkVersion "30.0.16248370"
}
```
<table>
  <tr>
    <th>Platform</th>
    <th>Package</th>
    <th>Size (Bytes)</th>
    <th>SHA1 Checksum</th>
  </tr>
  <tr>
    <td>Windows (x86_64)</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r30-windows.zip">android-ndk-r30-windows.zip</a></td>
    <td>727980788</td>
    <td>9bf167a1985fa7d4a036186b78f702eab9179408</td>
  </tr>
  <tr>
    <td>Mac (arm64/x86_64)</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r30-darwin.dmg">android-ndk-r30-darwin.dmg</a></td>
    <td>1072970961</td>
    <td>48591224b6657f46eebbc9d95d4af09bbed8d107</td>
  </tr>
  <tr>
    <td>Linux (x86_64)</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r30-linux.zip">android-ndk-r30-linux.zip</a></td>
    <td>738633529</td>
    <td>5107f898313790e449e87eee2183d9a20602dee9</td>
  </tr>
</table>

### NDK r31 Beta 1

[[Supported|NDK-Release-Process]] until NDK r31 Beta 2 is released

[[Changelog|Changelog-r31]]

```gradle
android {
    ndkVersion "31.0.16996043"
}
```
<table>
  <tr>
    <th>Platform</th>
    <th>Package</th>
    <th>Size (Bytes)</th>
    <th>SHA1 Checksum</th>
  </tr>
  <tr>
    <td>Windows (x86_64)</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r31-beta1-windows.zip">android-ndk-r31-beta1-windows.zip</a></td>
    <td>763406116</td>
    <td>e2881e9df4ef2b150c5aeb01a7a310ee36d301cb</td>
  </tr>
  <tr>
    <td>Mac (arm64/x86_64)</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r31-beta1-darwin.dmg">android-ndk-r31-beta1-darwin.dmg</a></td>
    <td>1134531017</td>
    <td>f9a75f717fca887488b23cf1345300e4a07d05d3</td>
  </tr>
  <tr>
    <td>Linux (x86_64)</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r31-beta1-linux-x86_64.zip">android-ndk-r31-beta1-linux-x86_64.zip</a></td>
    <td>790644945</td>
    <td>2447e89ff0cba8cfd78a8d9cc5030a8fb9c20c40</td>
  </tr>
  <tr>
    <td>Linux (arm64)</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r31-beta1-linux-arm64.zip">android-ndk-r31-beta1-linux-arm64.zip</a></td>
    <td>687475634</td>
    <td>be1d2d5505fcee614bb81e43b77abf06b8751be3</td>
  </tr>
</table>

## Release schedule

The NDK releases on a roughly semiannual basis. One release a year is designated
as a Long Term Support (LTS) release that will receive backports until the next
LTS is released. Each version is first released as a beta and then a release
candidate before being shipped to stable. Multiple betas and release candidates
are a possibility if the first beta does not meet our promotion criteria, but
there will always be at least one of each. We provide an expected release date
which is the goal dates of the next NDK. For details, see
[NDK Release Process](/android/ndk/wiki/NDK-Release-Process).

### NDK r31

| Release | Expected Release Date |
| ------- | --------------------- |
| Beta 1  | Released              |
| Beta 2  | Jan 30, 2026          |
| RC 1    | TBD                   |
| Release | TBD                   |
