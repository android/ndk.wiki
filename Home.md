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

### NDK r27c (2024 LTS)

[[Supported|NDK-Release-Process]] until at least 2025-07-16

[[Changelog|Changelog-r27]]

```gradle
android {
    ndkVersion "27.2.12479018"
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
    <td><a href="https://dl.google.com/android/repository/android-ndk-r27c-windows.zip">android-ndk-r27c-windows.zip</a></td>
    <td>781511249</td>
    <td>ac5f7762764b1f15341094e148ad4f847d050c38</td>
  </tr>
  <tr>
    <td>macOS</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r27c-darwin.dmg">android-ndk-r27c-darwin.dmg</a></td>
    <td>921212233</td>
    <td>04d8c43eb4e884c4b16bbf7733ac9179a13b7b20</td>
  </tr>
  <tr>
    <td>Linux</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r27c-linux.zip">android-ndk-r27c-linux.zip</a></td>
    <td>663987688</td>
    <td>090e8083a715fdb1a3e402d0763c388abb03fb4e</td>
  </tr>
</table>

### NDK r28

[[Supported|NDK-Release-Process]] until NDK r29 is released

[[Changelog|Changelog-r28]]

```gradle
android {
    ndkVersion "28.2.13676358"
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
    <td><a href="https://dl.google.com/android/repository/android-ndk-r28c-windows.zip">android-ndk-r28c-windows.zip</a></td>
    <td>748118221</td>
    <td>086bba43ff2f5eb0e387b15c8278bb4e0d89ba1d</td>
  </tr>
  <tr>
    <td>macOS</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r28c-darwin.dmg">android-ndk-r28c-darwin.dmg</a></td>
    <td>1049465798</td>
    <td>60e8efb121aa7ce9857afbffa17b2da4c37b515a</td>
  </tr>
  <tr>
    <td>Linux</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r28c-linux.zip">android-ndk-r28c-linux.zip</a></td>
    <td>722261334</td>
    <td>a7b54a5de87fecd125a17d54f73c446199e72a64</td>
  </tr>
</table>

### NDK r29

[[Supported|NDK-Release-Process]] until NDK r30 is released

[[Changelog|Changelog-r29]]

```gradle
android {
    ndkVersion "29.0.13599879"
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
    <td><a href="https://dl.google.com/android/repository/android-ndk-r29-beta2-windows.zip">android-ndk-r29-beta2-windows.zip</a></td>
    <td>821169899</td>
    <td>59b665f7506f1079771393f2c90f3cb29817ecfb</td>
  </tr>
  <tr>
    <td>macOS</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r29-beta2-darwin.dmg">android-ndk-r29-beta2-darwin.dmg</a></td>
    <td>1131839335</td>
    <td>39c72b0aaaa4c5202d355483535e2b4f4375d10a</td>
  </tr>
  <tr>
    <td>Linux</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r29-beta2-linux.zip">android-ndk-r29-beta2-linux.zip</a></td>
    <td>773244047</td>
    <td>06c29d6764526fb51407d08fcead41247ddd3b70</td>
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

### NDK r29

| Release | Expected Release Date |
| ------- | --------------------- |
| Beta 1  | Released!             |
| Beta 2  | Released!             |
| RC 1    | July 2025             |
| Release | August 2025           |
