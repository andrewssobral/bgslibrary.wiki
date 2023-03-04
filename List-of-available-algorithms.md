# **43** algorithms are available in BGSLibrary


Algorithm compatibility across OpenCV versions
---------------------------------------------------
| Algorithm | OpenCV < 3.0 (42) | 3.0 <= OpenCV <= 3.4.7 (41) | 3.4.7 < OpenCV < 4.0 (39) | OpenCV >= 4.0 (26) |
|--------------------------------|:-----------:|:----------------------:|:---------------------:|:------------:|
| AdaptiveBackgroundLearning | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| AdaptiveSelectiveBackgroundLearning | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| CodeBook | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| DPAdaptiveMedian | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: |
| DPEigenbackground | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: |
| DPGrimsonGMM | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: |
| DPMean | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: |
| DPPratiMediod | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: |
| DPTexture | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: |
| DPWrenGA | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: |
| DPZivkovicAGMM | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: |
| FrameDifference | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| FuzzyChoquetIntegral | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| FuzzySugenoIntegral | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| GMG | :heavy_check_mark: | :x: | :x: | :x: |
| IndependentMultimodal | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| KDE | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| KNN | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| LBAdaptiveSOM | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| LBFuzzyAdaptiveSOM | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| LBFuzzyGaussian | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| LBMixtureOfGaussians | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| LBP_MRF | :heavy_check_mark: | :heavy_check_mark: | :x: | :x: |
| LBSimpleGaussian | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| LOBSTER | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| MixtureOfGaussianV1 | :heavy_check_mark: | :x: | :x: | :x: |
| MixtureOfGaussianV2 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| MultiCue | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: |
| MultiLayer | :heavy_check_mark: | :heavy_check_mark: | :x: | :x: |
| PAWCS | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| PixelBasedAdaptiveSegmenter | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| SigmaDelta | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| StaticFrameDifference | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| SuBSENSE | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| T2FGMM_UM | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: |
| T2FGMM_UV | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: |
| T2FMRF_UM | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: |
| T2FMRF_UV | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: |
| TwoPoints | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| ViBe | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| VuMeter | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| WeightedMovingMean | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| WeightedMovingVariance | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |



Algorithm authors and references
---------------------------------------------------

|<sub>Type                       </sub>|<sub>Algorithm name <br/>(click to see the source code)                              </sub>|<sub>                   Author(s)                          </sub>|<sub> Contributor(s) </sub>|
|--------------------------------------|-------------------------------------------------------|:--------------------------------------------------------------:|:-------------------------:|
|<sub>**Basic:**                 </sub>|                                                       |                                                                |                           |
|                                      |<sub>[Static Frame Difference][10]                     </sub>|<sub> -                                                   </sub>|<sub>        -       </sub>|
|                                      |<sub>[Frame Difference][20]                            </sub>|<sub> -                                                   </sub>|<sub>        -       </sub>|
|                                      |<sub>[Weighted Moving Mean][30]                        </sub>|<sub> -                                                   </sub>|<sub>        -       </sub>|
|                                      |<sub>[Weighted Moving Variance][40]                    </sub>|<sub> -                                                   </sub>|<sub>        -       </sub>|
|                                      |<sub>[Adaptive Background Learning][50]                </sub>|<sub> -                                                   </sub>|<sub>        -       </sub>|
|                                      |<sub>[Adaptive-Selective Background Learning][60]      </sub>|<sub> -                                                   </sub>|<sub>        -       </sub>|
|                                      |<sub>[Temporal Mean][70]                               </sub>|<sub> -                                                   </sub>|<sub>        1       </sub>|
|                                      |<sub>[Adaptive Median][80]                             </sub>|<sub>[McFarlane and Schofield (1995)][81]                      </sub>|<sub>        1       </sub>|
|                                      |<sub>[Temporal Median][90]                             </sub>|<sub>[Cucchiara et al. (2003)][91] and [Calderara et al. (2006)][92] </sub>|<sub>        1       </sub>|
|                                      |<sub>[Sigma-Delta][100]                                 </sub>|<sub>[Manzanera and Richefeu (2004)][101]                       </sub>|<sub>       11       </sub>|
|                                      |                                                       |                                                                |                           |
|<sub>**Fuzzy:**                 </sub>|                                                       |                                                                |                           |
|                                      |<sub>[Fuzzy Sugeno Integral](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/tb/FuzzySugenoIntegral.cpp)                       </sub>|<sub>[Hongxun Zhang and De Xu (2006)](http://www.springerlink.com/content/m73165175218731l/)                       </sub>|<sub>        2       </sub>|
|                                      |<sub>[Fuzzy Choquet Integral](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/tb/FuzzyChoquetIntegral.cpp)                      </sub>|<sub>[Baf et al. (2008)](http://ieeexplore.ieee.org/xpl/freeabs_all.jsp?arnumber=4630604)                                    </sub>|<sub>        2       </sub>|
|                                      |<sub>[Fuzzy Gaussian](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/lb/LBFuzzyGaussian.cpp)                              </sub>|<sub>[Wren (1997)](http://ieeexplore.ieee.org/xpl/freeabs_all.jsp?arnumber=598236) with [Sigari et al. (2008)](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.113.9538) approach       </sub>|<sub>        3       </sub>|
|                                      |                                                       |                                                                |                           |
|<sub>**Single gaussian:**       </sub>|                                                       |                                                                |                           |
|                                      |<sub>[Gaussian Average](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/dp/DPWrenGABGS.cpp)                            </sub>|<sub>[Wren (1997)](http://ieeexplore.ieee.org/xpl/freeabs_all.jsp?arnumber=598236)                                          </sub>|<sub>        1       </sub>|
|                                      |<sub>[Simple Gaussian](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/lb/LBSimpleGaussian.cpp)                             </sub>|<sub>[Benezeth et al. (2008)](http://ieeexplore.ieee.org/xpl/freeabs_all.jsp?arnumber=4760998)                               </sub>|<sub>        3       </sub>|
|                                      |                                                       |                                                                |                           |
|<sub>**Multiple gaussians:**    </sub>|                                                       |                                                                |                           |
|                                      |<sub>[Gaussian Mixture Model (GMM or MoG)](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/dp/DPGrimsonGMMBGS.cpp)         </sub>|<sub>[Stauffer and Grimson (1999)](http://ieeexplore.ieee.org/xpl/freeabs_all.jsp?arnumber=784637)                          </sub>|<sub>        1       </sub>|
|                                      |<sub>[Gaussian Mixture Model (GMM or MoG)](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/MixtureOfGaussianV1BGS.cpp)         </sub>|<sub>[KadewTraKuPong and Bowden (2001)](http://link.springer.com/chapter/10.1007%2F978-1-4615-0913-4_11)                     </sub>|<sub>        0       </sub>|
|                                      |<sub>[Gaussian Mixture Model (GMM or MoG)](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/MixtureOfGaussianV2BGS.cpp)         </sub>|<sub>[Zivkovic (2004)](http://ieeexplore.ieee.org/xpl/freeabs_all.jsp?arnumber=1333992)                                      </sub>|<sub>        0       </sub>|
|                                      |<sub>[Gaussian Mixture Model (GMM or MoG)](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/dp/DPZivkovicAGMMBGS.cpp)         </sub>|<sub>[Zivkovic (2004)](http://ieeexplore.ieee.org/xpl/freeabs_all.jsp?arnumber=1333992)                                      </sub>|<sub>        1       </sub>|
|                                      |<sub>[Gaussian Mixture Model (GMM or MoG)](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/lb/LBMixtureOfGaussians.cpp)         </sub>|<sub>Laurence Bender implementation (GMM with Mahalanobis distance) ([related paper](https://hal.archives-ouvertes.fr/hal-00338206/en/))      </sub>|<sub>        3       </sub>|
|                                      |                                                       |                                                                |                           |
|<sub>**Type-2 Fuzzy:**          </sub>|                                                       |                                                                |                           |
|                                      |<sub>[Type-2 Fuzzy GMM-UM](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/tb/T2FGMM_UM.cpp)                         </sub>|<sub>[Baf et al. (2008)](http://dl.acm.org/citation.cfm?id=1486056)                                    </sub>|<sub>        2       </sub>|
|                                      |<sub>[Type-2 Fuzzy GMM-UV](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/tb/T2FGMM_UV.cpp)                         </sub>|<sub>[Baf et al. (2008)](http://dl.acm.org/citation.cfm?id=1486056)                                    </sub>|<sub>        2       </sub>|
|                                      |<sub>[Type-2 Fuzzy GMM-UM with MRF](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/tb/T2FMRF_UM.cpp)                </sub>|<sub>[Zhao et al. (2012)](http://link.springer.com/chapter/10.1007%2F978-3-642-35286-7_23)                                   </sub>|<sub>        2       </sub>|
|                                      |<sub>[Type-2 Fuzzy GMM-UV with MRF](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/tb/T2FMRF_UV.cpp)                </sub>|<sub>[Zhao et al. (2012)](http://link.springer.com/chapter/10.1007%2F978-3-642-35286-7_23)                                   </sub>|<sub>        2       </sub>|
|                                      |                                                       |                                                                |                           |
|<sub>**Multiple features:**     </sub>|                                                       |                                                                |                           |
|                                      |<sub>[Texture BGS](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/dp/DPTextureBGS.cpp)                                 </sub>|<sub>[Heikkila et al. (2006)](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=1597122&tag=1)                               </sub>|<sub>        1       </sub>|
|                                      |<sub>[Texture-Based Foreground Detection with MRF](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/ck/LbpMrf.cpp) </sub>|<sub>[Csaba Kertész (2011)](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.359.4338)                                 </sub>|<sub>        8       </sub>|
|                                      |<sub>[Multi-Layer BGS](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/jmo/MultiLayerBGS.cpp)                             </sub>|<sub>[Jian Yao and Jean-Marc Odobez (2007)](http://ieeexplore.ieee.org/xpl/freeabs_all.jsp?arnumber=4270495)                 </sub>|<sub>        4       </sub>|
|                                      |<sub>[MultiCue BGS](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/sjn/SJN_MultiCueBGS.cpp)                                </sub>|<sub>[SeungJong Noh and Moongu Jeon (2012)](http://link.springer.com/chapter/10.1007%2F978-3-642-37431-9_38)                 </sub>|<sub>        10      </sub>|
|                                      |<sub>[SuBSENSE](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/pl/SuBSENSE.cpp)                                    </sub>|<sub>[Pierre-Luc et al. (2014)](http://ieeexplore.ieee.org/xpl/freeabs_all.jsp?arnumber=6910015)                             </sub>|<sub>        12      </sub>|
|                                      |<sub>[LOBSTER](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/pl/LOBSTER.cpp)                                     </sub>|<sub>[Pierre-Luc and Guillaume-Alexandre (2014)](http://ieeexplore.ieee.org/xpl/freeabs_all.jsp?arnumber=6836059)            </sub>|<sub>        12      </sub>|
|                                      |                                                       |                                                                |                           |
|<sub>**Non-parametric:**        </sub>|                                                       |                                                                |                           |
|                                      |<sub>[GMG](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/GMG.cpp)                                         </sub>|<sub>[Godbehere et al. (2012)](http://ieeexplore.ieee.org/xpl/freeabs_all.jsp?arnumber=6315174)                              </sub>|<sub>        0       </sub>|
|                                      |<sub>[VuMeter](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/av/VuMeter.cpp)                                     </sub>|<sub>[Goyat et al. (2006)](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=1706852)                                  </sub>|<sub>        6       </sub>|
|                                      |<sub>[KDE](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/ae/KDE.cpp)                                         </sub>|<sub>[Elgammal et al. (2000)](http://link.springer.com/chapter/10.1007%2F3-540-45053-X_48)                               </sub>|<sub>        7       </sub>|
|                                      |<sub>[IMBS](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/db/IndependentMultimodalBGS.cpp)                                        </sub>|<sub>[Domenico Bloisi and Luca Iocchi (2012)](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.414.7754)               </sub>|<sub>        9       </sub>|
|<sub>*(only in opencv3 branch)* </sub>|<sub>[KNN Background Subtractor](https://github.com/andrewssobral/bgslibrary/blob/opencv3/package_bgs/KNNBGS.cpp)                   </sub>|<sub>[Zoran Zivkovic and Ferdinand van der Heijden](http://www.sciencedirect.com/science/article/pii/S0167865505003521)                                                     </sub>|<sub>        0       </sub>|
|                                      |                                                       |                                                                |                           |
|<sub>**Subspace:**              </sub>|                                                       |                                                                |                           |
|                                      |<sub>[Eigenbackground / SL-PCA](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/dp/DPEigenbackgroundBGS.cpp)                    </sub>|<sub>[Oliver et al. (2000)](http://ieeexplore.ieee.org/xpl/freeabs_all.jsp?arnumber=868684)                                 </sub>|<sub>        1       </sub>|
|                                      |                                                       |                                                                |                           |
|<sub>**Neural and neuro-fuzzy:**</sub>|                                                       |                                                                |                           |
|                                      |<sub>[Adaptive SOM](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/lb/LBAdaptiveSOM.cpp)                                </sub>|<sub>[Maddalena and Petrosino (2008)](http://dl.acm.org/citation.cfm?id=2321600)                       </sub>|<sub>        3       </sub>|
|                                      |<sub>[Fuzzy Adaptive SOM](https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/lb/LBFuzzyAdaptiveSOM.cpp)                          </sub>|<sub>[Maddalena and Petrosino (2010)](http://www.springerlink.com/content/112681k31222013n/)                       </sub>|<sub>        3       </sub>|


<sub>Legend:</sub>
* <sub>(0) native from [OpenCV](http://docs.opencv.org/trunk/doc/tutorials/video/background_subtraction/background_subtraction.html).</sub>
* <sub>(1) thanks to [Donovan Parks](http://dparks.wikidot.com/source-code).</sub>
* <sub>(2) thanks to [Thierry Bouwmans](http://sites.google.com/site/thierrybouwmans/), [Fida EL BAF](https://sites.google.com/site/fidaelbaf/) and Zhenjie Zhao.</sub>
* <sub>(3) thanks to [Laurence Bender](http://scene.sourceforge.net/).</sub>
* <sub>(4) thanks to [Jian Yao and Jean-Marc Odobez](http://www.idiap.ch/~odobez/human-detection/related-publications.html).</sub>
* <sub>(5) thanks to [Martin Hofmann, Philipp Tiefenbacher and Gerhard Rigoll](https://sites.google.com/site/pbassegmenter/home).</sub>
* <sub>(6) thanks to Lionel Robinault and [Antoine Vacavant](http://isit.u-clermont1.fr/~anvacava/index.html).</sub>
* <sub>(7) thanks to [Ahmed Elgammal](http://www.cs.rutgers.edu/~elgammal/Web_Page/Ahmed_Elgammal_Web_Page.html).</sub>
* <sub>(8) thanks to [Csaba Kertész](http://www.linkedin.com/pub/csaba-kert%C3%A9sz/8/341/6b6).</sub>
* <sub>(9) thanks to [Domenico Daniele Bloisi](http://www.dis.uniroma1.it/~bloisi/software/imbs.html).</sub>
* <sub>(10) thanks to [SeungJong Noh](http://www.informatik.uni-trier.de/~ley/pers/hd/n/Noh:SeungJong).</sub>
* <sub>(11) thanks to [Benjamin Laugraud](http://www.montefiore.ulg.ac.be/~blaugraud/index.php).</sub>
* <sub>(12) thanks to [Pierre-Luc St-Charles](http://scholar.google.ca/citations?user=30mr9vYAAAAJ&hl=en).</sub>

[10]:https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/StaticFrameDifferenceBGS.cpp
[20]:https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/FrameDifferenceBGS.cpp
[30]:https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/WeightedMovingMeanBGS.cpp
[40]:https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/WeightedMovingVarianceBGS.cpp
[50]:https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/AdaptiveBackgroundLearning.cpp
[60]:https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/AdaptiveSelectiveBackgroundLearning.cpp
[70]:https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/dp/DPMeanBGS.cpp
[80]:https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/dp/DPAdaptiveMedianBGS.cpp
[81]:http://link.springer.com/article/10.1007%2FBF01215814
[90]:https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/dp/DPPratiMediodBGS.cpp
[91]:http://ieeexplore.ieee.org/xpl/freeabs_all.jsp?arnumber=957036
[92]:http://dl.acm.org/citation.cfm?id=1178814
[100]:https://github.com/andrewssobral/bgslibrary/blob/master/package_bgs/bl/SigmaDeltaBGS.cpp
[101]:http://dl.acm.org/citation.cfm?id=1222999