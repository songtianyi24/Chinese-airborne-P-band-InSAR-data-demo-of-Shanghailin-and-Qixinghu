# Chinese-airborne-P-band-InSAR-data-demo-of-Shanghailin-and-Qixinghu

This dataset is used in the submitted manuscript “A generalized truncated double-Gaussian model for forest vertical structural information inversion using P-band InSAR with three-baseline data”.

The data are provided as a series of MAT files containing four 4-D double-precision arrays. They can be opened and processed using MATLAB. They are the interferogram patches from Chinese airborne P-band InSAR datasets of the Shanghailin and Qixinghu study areas. Arrays with “Coh” in their names are correlation coefficients, and arrays with “Pha” in their names are wrapped interferometric phases after flat-earth removal and baseline error compensation (please refer to (Shi et al. 2026)). The description of each array is as follows:

-- Coh_Shanghailin, Pha_Shanghailin: the dimensions of both arrays are [height, width, 11, 12]. They correspond to all interferometric pairs from 12 repeat-pass HV polarization SAR images covering the Shanghailin study area. The numbers 1 to 12 in the third and fourth dimensions correspond to SHL4410, SHL4230, SHL4260, SHL4290, SHL4320, SHL4350, SHL4380, SHL4440, SHL4470, SHL4500, SHL4530, and SHL4570, respectively. The third dimension represents the master image, and the fourth dimension represents the slave image. For example, the correlation coefficient of the interferometric pair with SHL4410 as the master image and SHL4230 as the slave image is given by Coh_Shanghailin (:,:,1,2); the phase of the interferometric pair with SHL4530 as the master image and SHL4570 as the slave image is given by Pha_Shanghailin (:,:,11,12).

-- Coh_Qixinghu, Pha_Qixinghu: the dimensions of both arrays are [height, width, 11, 12]. They correspond to all interferometric pairs from 12 repeat-pass HV polarization SAR images covering the Qixinghu study area. The numbers 1 to 12 in the third and fourth dimensions correspond to QXH4410, QXH4230, QXH4260, QXH4290, QXH4320, QXH4350, QXH4380, QXH4440, QXH4470, QXH4500, QXH4530, and QXH4570, respectively. The third dimension represents the master image, and the fourth dimension represents the slave image. For example, the correlation coefficient of the interferometric pair with QXH4410 as the master image and QXH4230 as the slave image is given by Coh_Qixinghu (:,:,1,2); the phase of the interferometric pair with QXH4530 as the master image and QXH4570 as the slave image is given by Pha_Qixinghu (:,:,11,12).

Any researchers having any questions about our research are welcome to contact: 

Tianyi Song (songtianyi@whu.edu.cn), Lei Shi (shi.lei@whu.edu.cn)

Shi, Lei, Tianyi Song, Weidong Sun, Jie Yang, Lingli Zhao, Pingxiang Li, Lei Zhao, Pingping Huang, and Liangpei Zhang. 2026. “Hybrid geometry calibration model-based baseline error compensation of TomoSAR at a small squint angle for forest vertical structure estimation.”  GIScience & Remote Sensing 63 (1):2774536.
