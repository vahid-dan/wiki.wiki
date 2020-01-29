# Build WebRTC Libraries for Ubuntu with wolfSSL Support

| | Description |
|---|---|
| **Tested on** | Ubuntu 18.04 |
| **Time** | ~ 45 Minutes |
| **Question(s)** | - How to build WebRTC on Linux?<br /> - How to extract WebRTC static libraries for building IPOP? |
| **Objective(s)**| - Build the WebRTC Libraries<br /> - Extract required WebRTC Static Libraries for Building IPOP |

## Install Dependencies

```shell
sudo apt-get update && sudo apt-get -y install git python
```

## Install Toolchain

```shell
mkdir -p ~/workspace/ && cd ~/workspace/
```

Install the Chromium depot tools

  First, get the repository of `depot_tools`:
  
  ```shell
  git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
  ```
  Then, add `depot_tools` to your PATH:

  ```shell
  export PATH=`pwd`/depot_tools:"$PATH"
  ```

## Install wolfSSL

```shell
git clone https://github.com/wolfSSL/wolfssl.git
cd wolfssl
./autogen.sh
./configure --enable-opensslall --enable-keygen --enable-rsapss --enable-aesccm \
    --enable-aesctr --enable-des3 --enable-camellia --enable-curve25519 --enable-ed25519 \
    --enable-dtls --enable-certgen --enable-certreq --enable-certext --enable-tlsv10 \
    CFLAGS="-DWOLFSSL_PUBLIC_MP -DWOLFSSL_DES_ECB"
make
make check
sudo make install
```

## Download the WebRTC source code
1.  Create a working directory, enter it, and run `fetch webrtc` (beware `fetch` requires python2.x):

  ```shell
  mkdir webrtc-checkout
  cd webrtc-checkout
  fetch --nohooks webrtc
  ```

2.  These instructions work on branch-heads/57.
  ```shell
  cd src
  git checkout branch-heads/57
  ```

3.  Download the code
  ```shell
  gclient sync
  ```

**Note:** _The download will take a while, but it no longer downloads the Chromium repository after branch-head/57. Do not interrupt this step or you may need to start all over again (a new gclient sync may be enough, but you might also need to wipe your webrtc_checkout\src folder and start over)._


## (Optional) Update your checkout
To update an existing checkout, you can run

```shell
git rebase-update
gclient sync
```
The first command updates the primary Chromium source repository and rebases any of your local branches on top of tip-of-tree (aka the Git branch origin/master). If you don't want to use this script, you can also just use git pull or other common Git commands to update the repo.

The second command syncs the sub-repositories to the appropriate versions and re-runs the hooks as needed.

```shell
git remote add wolf https://github.com/dgarske/webrtc.git
git fetch wolf
git checkout wolf_57
gclient sync
```

**Note:** Git may complain about existing files when switching to wolf_57 branch. To resolve that, delete the conflicting directories:

```shell
rm -rf testing/gmock/include/gmock
rm -rf testing/gtest/include/gtest
```

## Build WebRTC Libraries
These gn flags are critical for compatiabilty with tincan. Turn off iterator_debugging or the mangled symbol names will not match; it causes a debug prefix to added to STL container names. Also, all the pieces of libboringssl do not get assembled. My approach to was to turn off component builds and switch from a shared to a static library and then manually create the libboringssl_asm.a file. 

  Beware it requires to have the `gtk+-2.0` package.

  The default configuration is for a 64-bit debug build:
  ```shell
  gn clean out/debug
  gn gen out/debug "--args=enable_iterator_debugging=false is_component_build=false rtc_build_wolfssl=true rtc_build_ssl=false rtc_ssl_root=\"/usr/local/include\""
  ninja -C out/debug/ -t clean
  ninja -C out/debug/ field_trial_default protobuf_lite p2p base jsoncpp
  ```  
  To create a 64-bit release build you must set `is_debug = false`.
  ```shell
  gn clean out/release
  gn gen out/release "--args=enable_iterator_debugging=false is_component_build=false is_debug=false rtc_build_wolfssl=true rtc_build_ssl=false rtc_ssl_root=\"/usr/local/include\""
  ninja -C out/release/ -t clean
  ninja -C out/release/ field_trial_default protobuf_lite p2p base jsoncpp
  ```

#### Testing WebRTC

```shell
cd webrtc/examples/
gn gen out/debug
ninja -C out/debug/ -t clean
ninja -C out/debug/

cd out/debug
./peerconnection_server &
./peerconnection_client
```

## Extract the static libraries 

### Get TinCan Source Code

Switch to the workspace directory:

```shell
cd ~/workspace/
```
Create `ipop-project` directory and download the TinCan repository there:

**For `master` branch (Development):**

```shell
mkdir -p ipop-project/ && git clone https://github.com/ipop-project/Tincan.git ipop-project/Tincan
```

**For other branches, for instance `bh1` (Latest Stable Release):**

```shell
mkdir -p ipop-project/ && git clone -b bh1 --single-branch https://github.com/ipop-project/Tincan.git ipop-project/Tincan
```

Then:

```shell
mkdir -p ipop-project/Tincan/external/3rd-Party-Libs/release ipop-project/Tincan/external/3rd-Party-Libs/debug
```

### Copy the WebRTC Libraries to TinCan

These freshly built libraries will replace the existing libraries.

Currently, the libraries we need from out/Debug_x64 and out/Release_x64 are: 

**Release**

```shell
ar -rcs Tincan/external/3rd-Party-Libs/release/libjsoncpp.a webrtc-checkout/src/out/release/obj/third_party/jsoncpp/jsoncpp/json_reader.o webrtc-checkout/src/out/release/obj/third_party/jsoncpp/jsoncpp/json_value.o webrtc-checkout/src/out/release/obj/third_party/jsoncpp/jsoncpp/json_writer.o

cp webrtc-checkout/src/out/release/obj/webrtc/p2p/librtc_p2p.a Tincan/external/3rd-Party-Libs/release
cp webrtc-checkout/src/out/release/obj/webrtc/p2p/libstunprober.a Tincan/external/3rd-Party-Libs/release
cp webrtc-checkout/src/out/release/obj/webrtc/base/librtc_base_approved.a Tincan/external/3rd-Party-Libs/release
cp webrtc-checkout/src/out/release/obj/webrtc/base/librtc_task_queue.a Tincan/external/3rd-Party-Libs/release
cp webrtc-checkout/src/out/release/obj/webrtc/base/librtc_base.a Tincan/external/3rd-Party-Libs/release
cp webrtc-checkout/src/out/release/obj/webrtc/libwebrtc_common.a Tincan/external/3rd-Party-Libs/release
cp webrtc-checkout/src/out/release/obj/base/third_party/libevent/libevent.a Tincan/external/3rd-Party-Libs/release
cp webrtc-checkout/src/out/release/obj/third_party/protobuf/libprotobuf_lite.a Tincan/external/3rd-Party-Libs/release
cp webrtc-checkout/src/out/release/obj/webrtc/system_wrappers/libfield_trial_default.a ipop-project/Tincan/external/3rd-Party-Libs/release
```

**Debug**

```shell
ar -rcs Tincan/external/3rd-Party-Libs/debug/libjsoncpp.a webrtc-checkout/src/out/debug/obj/third_party/jsoncpp/jsoncpp/json_reader.o webrtc-checkout/src/out/debug/obj/third_party/jsoncpp/jsoncpp/json_value.o webrtc-checkout/src/out/debug/obj/third_party/jsoncpp/jsoncpp/json_writer.o

cp webrtc-checkout/src/out/debug/obj/webrtc/p2p/librtc_p2p.a Tincan/external/3rd-Party-Libs/debug
cp webrtc-checkout/src/out/debug/obj/webrtc/p2p/libstunprober.a Tincan/external/3rd-Party-Libs/debug
cp webrtc-checkout/src/out/debug/obj/webrtc/base/librtc_base_approved.a Tincan/external/3rd-Party-Libs/debug
cp webrtc-checkout/src/out/debug/obj/webrtc/base/librtc_task_queue.a Tincan/external/3rd-Party-Libs/debug
cp webrtc-checkout/src/out/debug/obj/webrtc/base/librtc_base.a Tincan/external/3rd-Party-Libs/debug
cp webrtc-checkout/src/out/debug/obj/webrtc/libwebrtc_common.a Tincan/external/3rd-Party-Libs/debug
cp webrtc-checkout/src/out/debug/obj/base/third_party/libevent/libevent.a Tincan/external/3rd-Party-Libs/debug
cp webrtc-checkout/src/out/debug/obj/third_party/protobuf/libprotobuf_lite.a Tincan/external/3rd-Party-Libs/debug
cp webrtc-checkout/src/out/debug/obj/webrtc/system_wrappers/libfield_trial_default.a ipop-project/Tincan/external/3rd-Party-Libs/debug
```

---

*These instructions are derived from following links and through experimentation with WebRTC itself. They may change as depot_tools and WebRTC are updated by their respective developers.

* [https://webrtc.org/native-code/development/](https://webrtc.org/native-code/development/)
* [https://webrtc.org/native-code/development/prerequisite-sw/](https://webrtc.org/native-code/development/prerequisite-sw/)
* [http://dev.chromium.org/developers/how-tos/install-depot-tools](http://dev.chromium.org/developers/how-tos/install-depot-tools)
* [https://chromium.googlesource.com/chromium/src/+/master/docs/windows_build_instructions.md](https://chromium.googlesource.com/chromium/src/+/master/docs/windows_build_instructions.md)
* [https://github.com/dgarske/Tincan/blob/wolf/README_wolf.md](https://github.com/dgarske/Tincan/blob/wolf/README_wolf.md)