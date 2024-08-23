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

### NDK r27 (2024 LTS)

[[Supported|NDK-Release-Process]] until at least 2025-07-16

[[Changelog|Changelog-r27]]

```gradle
android {
    ndkVersion "27.0.12077973"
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
    <td><a href="https://dl.google.com/android/repository/android-ndk-r27-windows.zip">android-ndk-r27-windows.zip</a></td>
    <td>781482169</td>
    <td>0ea2756e6815356831bda3af358cce4cdb6a981e</td>
  </tr>
  <tr>
    <td>macOS</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r27-darwin.dmg">android-ndk-r27-darwin.dmg</a></td>
    <td>921198814</td>
    <td>b06865a3655b41ae53b2e589908bcf90080e3650</td>
  </tr>
  <tr>
    <td>Linux</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r27-linux.zip">android-ndk-r27-linux.zip</a></td>
    <td>663957918</td>
    <td>5e5cd517bdb98d7e0faf2c494a3041291e71bdcc</td>
  </tr>
</table>

### NDK r26d (2023 LTS)

[[Supported|NDK-Release-Process]] until 2024-09-18

[[Changelog|Changelog-r26]]

```gradle
android {
    ndkVersion "26.3.11579264"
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
    <td><a href="https://dl.google.com/android/repository/android-ndk-r26d-windows.zip">android-ndk-r26d-windows.zip</a></td>
    <td>665022840</td>
    <td>c7ea35ffe916082876611da1a6d5618d15430c29</td>
  </tr>
  <tr>
    <td>macOS</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r26d-darwin.dmg">android-ndk-r26d-darwin.dmg</a></td>
    <td>1655224062</td>
    <td>703100c3d721b04e09f02f3fddc5f1f5ced28b10</td>
  </tr>
  <tr>
    <td>Linux</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r26d-linux.zip">android-ndk-r26d-linux.zip</a></td>
    <td>668556491</td>
    <td>fcdad75a765a46a9cf6560353f480db251d14765</td>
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
| Beta 1  | September 2024        |
| RC 1    | TBD                   |
| Release | TBD                   |
