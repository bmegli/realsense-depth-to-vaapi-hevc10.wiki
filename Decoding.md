After decoding HEVC encoded data to [P010LE](https://github.com/bmegli/hardware-video-encoder/issues/18#issuecomment-569501602) the Y plane contains the depth map.

Each value is 2 byte unsigned integer with 10 MSB set, 6 LSB as zeroes. It is enough to multiply the value by the `Depth Units` to get the distance in meters.

## Unprojection

If you need to convert the depth map to point cloud you will need to unproject the points to 3D.

Read the basics in librealsense [Projection in RealSense SDK 2.0](https://github.com/IntelRealSense/librealsense/wiki/Projection-in-RealSense-SDK-2.0).

The unprojection code is in librealsense [`rs2_deproject_pixel_to_point`](https://github.com/IntelRealSense/librealsense/blob/e9f05c55f88f6876633bd59fd1cb3848da64b699/src/rs.cpp#L3505), this is exactly what you need to do.

It may seem complex but if your camera doesn't use distortion model (like my D435 by default) this simplifies to a few lines of code.

See independent example of unprojection after decoding [here](https://github.com/bmegli/hardware-depth-unprojector/blob/899f32e8dcf4eea7698cb74ea9882bd5363ec2ea/hdu.c#L61).

## Camera intrinsics and distortion model

For unprojection you need to get the camera intrinsics (focal points, principal points) and distortion model. See [example](https://github.com/bmegli/realsense-network-hardware-video-encoder/blob/06c1f00c6ce2042e17734c47b345db088d7e7e9f/rnhve_hevc.cpp#L233).

If the distortion model coefficients are 0 your camera doesn't use distortion model. This simplifies unprojection greatly.

## Caveats

The camera intrinsics are expressed in pixel units and are valid only for the resolution you get them for. Intrinsics scale with resolution but this also depends on factors like changing FOV along changing resolution.

The distortion model doesn't scale with resolution (if your camera uses it).

If you don't know those details it's simplest to read the intrinsics and distortion model directly from the device for the resolution you use.

## All together

See examples:
- hardware decoder and unprojector [unhvd-native](https://github.com/bmegli/unhvd-native)
- hardware decoder, unprojector and renderer [UNHVD](https://github.com/bmegli/unity-network-hardware-video-decoder)
