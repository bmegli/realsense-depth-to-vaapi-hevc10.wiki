## CPU/GPU usage

Tested with 848x480, 30 fps.

- CPU usage reported by `htop` (core %)
- GPU usage reported by `intel_gpu_top`(render busy %)

The usage values [without](https://github.com/bmegli/realsense-depth-to-vaapi-hevc10/tree/benchmark-no-encoding)/[with](https://github.com/bmegli/realsense-depth-to-vaapi-hevc10/commit/c665d2d855211a8c28692c98e11fb6c413b7d898) encoding enabled.

| Platform               | CPU       | GPU          |  CPU usage    | GPU usage  |
|------------------------|-----------|--------------|---------------|------------|
| LattePanda Alpha       | M3-7Y30   |Intel HD 615  |    10/17%     |   0%/18%   |
| High end laptop (2017) | i7-7820HK |Intel HD 630  |    3%/10%     |   0%/14%   |

Here (Kaby Lake) we see that:

- GPU took part in encoding
   - 14% on laptop
   - 18% on LattePanda Alpha
- CPU was lightly used
   - 7% of 800% on 4-core HT laptop
   - 7% of 400% on 2-core HT LattePanda Alpha

On some architectures it is possible to use hardware/low power HEVC encoding (no GPU usage).
