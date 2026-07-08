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

[[Supported|NDK-Release-Process]] until r30 is released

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

### NDK r29

[[Supported|NDK-Release-Process]] until NDK r30 is released

[[Changelog|Changelog-r29]]

```gradle
android {
    ndkVersion "29.0.14206865"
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
    <td><a href="https://dl.google.com/android/repository/android-ndk-r29-windows.zip">android-ndk-r29-windows.zip</a></td>
    <td>833850862</td>
    <td>ab3bb30fbb9e6903666d60c55d11e78b04e07472</td>
  </tr>
  <tr>
    <td>macOS</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r29-darwin.dmg">android-ndk-r29-darwin.dmg</a></td>
    <td>1156294030</td>
    <td>0eecb29cfe791e039740e2a8bcf0af02b7132bd8</td>
  </tr>
  <tr>
    <td>Linux</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r29-linux.zip">android-ndk-r29-linux.zip</a></td>
    <td>783549481</td>
    <td>87e2bb7e9be5d6a1c6cdf5ec40dd4e0c6d07c30b</td>
  </tr>
</table>

### NDK r30 beta 2

[[Supported|NDK-Release-Process]] until NDK r30 rc1 is released

[[Changelog|Changelog-r30]]

```gradle
android {
    ndkVersion "30.0.15729638"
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
    <td><a href="https://dl.google.com/android/repository/android-ndk-r30-beta2-windows.zip">android-ndk-r30-beta2-windows.zip</a></td>
    <td>727029070</td>
    <td>5b5e308db4cfd7a51f5524f464dedec20682b5ed</td>
  </tr>
  <tr>
    <td>macOS</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r30-beta2-darwin.dmg">android-ndk-r30-beta2-darwin.dmg</a></td>
    <td>1071947863</td>
    <td>0efa8b1a835abba43bc4dfa2a000d81efe7e355e</td>
  </tr>
  <tr>
    <td>Linux</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r30-beta2-linux.zip">android-ndk-r30-beta2-linux.zip</a></td>
    <td>737229785</td>
    <td>069427047d18cc6e44369cd7b8e711bfc2c7a3b5</td>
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

### NDK r30

| Release | Expected Release Date |
| ------- | --------------------- |
| Beta 1  | Mar 19, 2026          |
| Beta 2  | Jul 8, 2026          |
| RC 1    | TBD                   |
| Release | TBD                   |
