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
    ndkVersion "28.0.13004108"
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
    <td><a href="https://dl.google.com/android/repository/android-ndk-r28-windows.zip">android-ndk-r28-windows.zip</a></td>
    <td>748943210</td>
    <td>f79a00c721dc5c15b2bf093d7bb2af96496a42b2</td>
  </tr>
  <tr>
    <td>macOS</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r28-darwin.dmg">android-ndk-r28-darwin.dmg</a></td>
    <td>1047230704</td>
    <td>ee3fbd3fc29b2133990aeb352494ac63e114c53e</td>
  </tr>
  <tr>
    <td>Linux</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r28-linux.zip">android-ndk-r28-linux.zip</a></td>
    <td>723148067</td>
    <td>894f469c5192a116d21f412de27966140a530ebc</td>
  </tr>
</table>

### NDK r29

[[Supported|NDK-Release-Process]] until NDK r30 is released

[[Changelog|Changelog-r29]]

```gradle
android {
    ndkVersion "29.0.13113456"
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
    <td><a href="https://dl.google.com/android/repository/android-ndk-r29-beta1-windows.zip">android-ndk-r29-beta1-windows.zip</a></td>
    <td>821548547</td>
    <td>90347ffa01dd1833b9ff116865958976fd66c264</td>
  </tr>
  <tr>
    <td>macOS</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r29-beta1-darwin.dmg">android-ndk-r29-beta1-darwin.dmg</a></td>
    <td>1131541755</td>
    <td>b3a8e0d8147de981478c8edefe4036440910ee46</td>
  </tr>
  <tr>
    <td>Linux</td>
    <td><a href="https://dl.google.com/android/repository/android-ndk-r29-beta1-linux.zip">android-ndk-r29-beta1-linux.zip</a></td>
    <td>773995428</td>
    <td>ec2d8801e42009edf66be853c1bab9ba216378f9</td>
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
| Beta 2  | TBD                   |
| RC 1    | TBD                   |
| Release | TBD                   |
