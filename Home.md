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
    <td>Windows</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r30-windows.zip">android-ndk-r30-windows.zip</a></td>
    <td>727980788</td>
    <td>9bf167a1985fa7d4a036186b78f702eab9179408</td>
  </tr>
  <tr>
    <td>macOS</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r30-darwin.dmg">android-ndk-r30-darwin.dmg</a></td>
    <td>1072970961</td>
    <td>48591224b6657f46eebbc9d95d4af09bbed8d107</td>
  </tr>
  <tr>
    <td>Linux</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r30-linux.zip">android-ndk-r30-linux.zip</a></td>
    <td>738633529</td>
    <td>5107f898313790e449e87eee2183d9a20602dee9</td>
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
| Beta 1  | Nov 30, 2026          |
| Beta 2  | TBD                   |
| RC 1    | TBD                   |
| Release | TBD                   |
