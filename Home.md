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

### NDK r27d (2024 LTS)

[[Supported|NDK-Release-Process]] until at least 2025-07-16

[[Changelog|Changelog-r27]]

```gradle
android {
    ndkVersion "27.3.13750724"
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
    <td><a href="https://dl.google.com/android/repository/android-ndk-r27d-windows.zip">android-ndk-r27d-windows.zip</a></td>
    <td>781506724</td>
    <td>56607cbccd3642d4a1991f6bb3114a00f884f426</td>
  </tr>
  <tr>
    <td>macOS</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r27d-darwin.dmg">android-ndk-r27d-darwin.dmg</a></td>
    <td>924374593</td>
    <td>80f11292080fab4e869799f1d23caa88dcf3c709</td>
  </tr>
  <tr>
    <td>Linux</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r27d-linux.zip">android-ndk-r27d-linux.zip</a></td>
    <td>663956036</td>
    <td>22105e410cf29afcf163760cc95522b9fb981121</td>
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
    ndkVersion "29.0.14033849"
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
    <td><a href="https://dl.google.com/android/repository/android-ndk-r29-beta4-windows.zip">android-ndk-r29-beta4-windows.zip</a></td>
    <td>833962952</td>
    <td>c99b0f02915cd47ba1b64f4ab3f0daf02281a9c7</td>
  </tr>
  <tr>
    <td>macOS</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r29-beta4-darwin.dmg">android-ndk-r29-beta4-darwin.dmg</a></td>
    <td>1156307084</td>
    <td>ee3e9914407dd40887b9fdac15cc70853cf16ac0</td>
  </tr>
  <tr>
    <td>Linux</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r29-beta4-linux.zip">android-ndk-r29-beta4-linux.zip</a></td>
    <td>783674133</td>
    <td>ecba553458e222a7c9b24945a3690e80a4730104</td>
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
| Beta 3  | Released!             |
| RC 1    | Released!             |
| Release | October 2025          |
