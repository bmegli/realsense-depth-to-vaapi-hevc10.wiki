## Program structure

- process user input (width, height, framerate, depth units, time to capture)
- init file for raw HEVC output
- init Realsense D400 device
- init VAAPI encoder with HVE
- read depth data from the camera
- encode to HEVC Main10 profile
- write to raw HEVC file
- cleanup

## The encoding

Realsense and VAAPI devices are configured to work together (no software depth processing on the host)
- VAAPI is configured for HEVC 10 bit per channel [P010LE](https://github.com/bmegli/hardware-video-encoder/issues/18#issuecomment-569501602) pixel format
- Realsense is configured to ouput P016LE (Y plane) compatible depth data
- P016LE data is binary compatible with P010LE data
- the data output by Realsense is directly fed to VAAPI hardware encoder
- the P010LE color data is filled with constant value

|  Pixel format  | Side |       |       |     |     |   |    |     |    |     |   |    | Side |
|--------------|-------- |-----|-----|----|----|---|---|----|---|----|---|---|--------|
|                  | MSB | 15 | 14 | ... | 7 | 6 | 5 | 4 | 3 | 2  |1 | 0 | LSB |
|  P016LE |           | x | x | ... | x | x | x | x | x | x  |x | x |       |
|  P010LE |           | x | x | ... | x | x | 0 | 0 | 0 | 0  |0 | 0 |      |

The P010LE has data only in 10 MSB, zeroes in 6 LSB (ignored values).

We have 10 bits to encode 16 bit Realsense depth data which means range/precission trade-off:
- the trade-off is controlled with Realsense `Depth Units` (0.0001 - 0.01)
- the best precision/worst range is 6.4 mm/6.5472 m (for `Depth Units` 0.0001)
- the worst precission/best range is 64 cm/654.72 m (for `Depth Units` 0.01)
- all trade-offs in between are possible

For range: 65472 in binary is 10 ones followed by 6 zeroes.\
For precision: we discard 6 bits of data (64 times worse precision than set in Depth Units).

The range above max P010LE encodable range is returned as 0.
The clamping is achieved with rs400 advanced mode (no depth processing on the host).

## Depth Units

Example `Depth Units` and resulting range/precision after encoding:

| Depth Units | Precision | Range    | Required firmware |
|-------------|-----------|----------|-------------------| 
|  0.0001     | 6.4 mm    |6.5472 m  |                   |
|   0.01      |  64 cm    |654.72 m  |                   |
| 0.000078125‬ |   5 mm    |  5.115 m | >= 5.12.1.0       |
| 0.000046875 |   3 mm    |  3.069 m | >= 5.12.1.0       |
| 0.0000390625|   2.5 mm  |  2.5575 m| >= 5.12.1.0       |
| 0.00003125  |   2 mm    |  2.046 m | >= 5.12.1.0       |
| 0.000015625 |   1 mm    |  1.023 m | >= 5.12.1.0       |
| 0.0000078125|   0.5 mm  | 0.5115 m | >= 5.12.1.0       |

## Decoding

There will come time when you will want to decode data and make some use of it.

After decoding HEVC encoded data to [P010LE](https://github.com/bmegli/hardware-video-encoder/issues/18#issuecomment-569501602) the Y plane contains the depth map.

Each value is 2 byte unsigned integer with 10 MSB set, 6 LSB as zeroes. It is enough to multiply the value by the `Depth Units` to get the distance in meters.

### Unprojection

If you need to covert the depth map to point cloud you will need to unproject the point to 3D.

Read the basics in librealsense [Projection in RealSense SDK 2.0](https://github.com/IntelRealSense/librealsense/wiki/Projection-in-RealSense-SDK-2.0).

The unprojection code is in librealsense [`rs2_deproject_pixel_to_point`](https://github.com/IntelRealSense/librealsense/blob/master/include/librealsense2/rsutil.h#L67), this is exactly what you need to do.

It may seem complex but if your camera doesn't use distortion model (like my D435 by default) this simplifies to a few lines of code.

See independent example of unprojection after decoding [here](https://github.com/bmegli/hardware-depth-unprojector/blob/master/hdu.c#L54).

### Camera intrinsics and distortion model

For unprojection you need to get the camera intrinsics (focal points, principal points) and distortion model. See [example](https://github.com/bmegli/realsense-network-hardware-video-encoder/blob/master/rnhve_hevc.cpp#L282).

If the distortion model coefficients are 0 your camera doesn't use distortion model. This simplifies unprojection greatly.

### Caveats

The camera intrinsics are expressed in pixel units and are valid only for the resolution you get them for. Intrinsics scale with resolution but this also depends on factors like changing FOV along changing resolution.

The distortion model doesn't scale with resolution (if your camera uses it).

If you don't know those details it's simplest to read the intrinsics and distortion model directly from the device for the resolution you use.

### All together

See examples:
- hardware decoder and unprojector [NHVD](https://github.com/bmegli/network-hardware-video-decoder/blob/master/nhvd.cpp)
- hardware decoder, unprojector and renderer [UNHVD](https://github.com/bmegli/unity-network-hardware-video-decoder)

## Beyond depth encoding

I am really surprised you got that far!

The next step in our journey is concerned with adding texture to depth encoding.

[RNHVE](https://github.com/bmegli/realsense-network-hardware-video-encoder) already does that. If you are interested see:
- its pipelines [documentation](https://github.com/bmegli/realsense-network-hardware-video-encoder/wiki/How-it-works#encoding-pipelines)
- specifically the [texture encoding](https://github.com/bmegli/realsense-network-hardware-video-encoder/wiki/Infrared-encoding-in-P010LE-UV-plane)

