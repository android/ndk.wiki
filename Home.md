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

### NDK r28 RC 1

[[Supported|NDK-Release-Process]] until NDK r29 is released

[[Changelog|Changelog-r28]]

```gradle
android {
    ndkVersion "28.0.12674087"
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
    <td><a href="https://dl.google.com/android/repository/android-ndk-r28-beta2-windows.zip">android-ndk-r28-beta2-windows.zip</a></td>
    <td>746919470</td>
    <td>410a9863a8c2559bd4bb1f29517ea525c41859ab</td>
  </tr>
  <tr>
    <td>macOS</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r28-beta2-darwin.dmg">android-ndk-r28-beta2-darwin.dmg</a></td>
    <td>1043488886</td>
    <td>55cd6fdfb4c69866841650f1b25043643d1ee43f</td>
  </tr>
  <tr>
    <td>Linux</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r28-beta2-linux.zip">android-ndk-r28-beta2-linux.zip</a></td>
    <td>721452166</td>
    <td>4b901eeb50a76ba521e4eb1e611cb43658b54440</td>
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
| RC 1    | Released!             |
| Release | Jan 2025              |
