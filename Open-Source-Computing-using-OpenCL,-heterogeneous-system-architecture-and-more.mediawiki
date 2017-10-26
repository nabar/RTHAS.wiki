This wiki is set up to deal with interesting open source computing related things.

One such topic is to get a working OpenCL solution for AMD GPU devices which cannot handle ROCm and uses amdgpu linux kernel driver and new linux kernels. Here we try to present information based on available patches, and snippets of information from various sites online in order for anyone to replicate everything.

Also, not all devices are supported by the AMD Hybrid-PRO driver package. Such as the G-Series SOCs 1st generation and 2nd generation. The information below is of interest for these devices or any other AMD chip featuring GCN 1.0, GCN 1.1 or newer.

It looks like maybe ROCm is coming to the Kaveri family of devices as well, which would also include the G-series 2nd generation SOCs. However, in order to use ROCm, there are many important pieces that must exists in the BIOS (IVRS, CRAT tables) to properly set-up the IOMMU and affinities. Many systems won't have these and hence will not be able to leverage the ROCm package.

This work is partially done at Mälardalen University (MDH), Embedded Systems Division at the School of Innovation, Design, and Engineering.

Contact us at:

http://www.es.mdh.se
Nandinbaatar Tsog (nandinbaatar.tsog at mdh.se)
Fredrik Bruhn (fredrik.bruhn at mdh.se)