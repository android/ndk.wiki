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

### NDK r27b (2024 LTS)

[[Supported|NDK-Release-Process]] until at least 2025-07-16

[[Changelog|Changelog-r27]]

```gradle
android {
    ndkVersion "27.1.12297006"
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
    <td><a href="https://dl.google.com/android/repository/android-ndk-r27b-windows.zip">android-ndk-r27b-windows.zip</a></td>
    <td>781495902</td>
    <td>3bb7efc850cd0af7707854b7e0d5c3b6a7153703</td>
  </tr>
  <tr>
    <td>macOS</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r27b-darwin.dmg">android-ndk-r27b-darwin.dmg</a></td>
    <td>921211770</td>
    <td>f8979ac0060742045209c742367f6bf5b88df796</td>
  </tr>
  <tr>
    <td>Linux</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r27b-linux.zip">android-ndk-r27b-linux.zip</a></td>
    <td>663976775</td>
    <td>6fc476b2e57d7c01ac0c95817746b927035b9749</td>
  </tr>
</table>

### NDK r28 beta 1

[[Supported|NDK-Release-Process]] until NDK r29 is released

[[Changelog|Changelog-r28]]

```gradle
android {
    ndkVersion "28.0.12433566"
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
    <td><a href="https://dl.google.com/android/repository/android-ndk-r28-beta1-windows.zip">android-ndk-r28-beta1-windows.zip</a></td>
    <td>746848976</td>
    <td>97328457d44dceae79f1cf488684419e0fec851a</td>
  </tr>
  <tr>
    <td>macOS</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r28-beta1-darwin.dmg">android-ndk-r28-beta1-darwin.dmg</a></td>
    <td>892872146</td>
    <td>f51c4f49d6576106fb20b22b51694208c3157cff</td>
  </tr>
  <tr>
    <td>Linux</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r28-beta1-linux.zip">android-ndk-r28-beta1-linux.zip</a></td>
    <td>626833250</td>
    <td>92dd6d941340624c4fc702ebc7e7cbd6faeb703d</td>
  </tr>
</table>

## Release schedule

The NDK releases on a roughly quarterly basis. One release a year is designated
as a Long Term Support (LTS) release that will receive backports until the next
LTS is released. Each version is first released as a beta and then a release
candidate before being shipped to stable. Multiple betas and release candidates
are a possibility if the first beta does not meet our promotion criteria, but
there will always be at least one of each. For details, see
[NDK Release Process](/android/ndk/wiki/NDK-Release-Process).

### NDK r28

| Release | Expected Release Date |
| ------- | --------------------- |
| Beta 1  | Released!             |
| Beta 2  | TBD, may not happen   |
| RC 1    | Oct/Nov 2024          |
| Release | TBD                   |
