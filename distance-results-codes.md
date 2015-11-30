Taken from the Distance for Windows user manual (p 322-323):

  1 – encounter rate        1 – number of observations (n)
                            2 – number of samples (k)
                            3 – effort (L or K or T)
                            4 – encounter rate (n/L or n/K or n/T)
                            5 – left truncation distance
                            6 – right truncation distance (w)
  2 – detection probability 1 – total number of parameters (m)
                            2 – AIC value
                            3 – chi-square test probability
                            4 – f(0) or h(0)
                            5 – probability of detection (Pw)
                            6 – effective strip width/detection radius (ESW/EDR)
                            7 – AICc
                            8 – BIC
                            9 – Log likelihood
                            10 – Kolmogorov-Smirnov test probability
                            11 – C-vM (uniform weighting) test probability
                            12 – C-vM (cosine weighting) test probability
                            13 – key function type
                            14 – adjustment series type
                            15 – number of key function parameters (NKP)
                            16 – number of adjustment term parameters (NAP)
                            17 – number of covariate parameters (NCP)
                            101 ... (100+m) – estimated value of each parameter
3 – cluster size            1 – average cluster size 1
                            2 – size-bias regression correlation (r)
                            3 – p-value for correlation significance (r-p)
                            4 – estimate of expected cluster size corrected for size bias 1
4 – density/abudance        1 – density of clusters (or animal density if non-clustered) 1
                            2 – density of animals 1
                            3 – number of animals, if survey area is specified 1


1 Values for CV, LCL, UCL and DF are included for these statistics.
2 Key function types are: 1 = uniform, 2 = half-normal, 3 = negative exponential, 4 = hazard rate
3 Adjustment series types are: 1 = simple polynomial, 2 = Hermite polynomial, 3 = cosine 4 Bootstrap CV calculated as bootstrap SE / bootstrap point estimate; df field here is the number of bootstraps
5 Statistic 101 corresponds with the parameter identified as A(1) in the results, 102 with A(2), etc.
                            4 – bootstrap density of clusters 1, 4 5 – bootstrap density of animals 1, 4