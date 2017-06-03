
The formula for the new f_con is:


![](http://mathurl.com/yadk4p3k.png)             for z>1 

![](http://mathurl.com/ybehhaqw.png)             for z<=1


Here I introduce two new parameters:

Zt: Threshold z

Zs: variance for the Gaussian term.

 Now we have 6 parameters: f0,A1,A2,A3,zt and zs.

 

I’m working on this model now and it works well for log[Mh]<13. 

Results from fitting separately: (The results are good when log[Mh]<13 and our f_cons are similar to Behroozi’s f_cons. The values of parameters for the best fitting model are available in these plots)

Our f_con vs Behroozi's f_con(Fitting separately):

logMh = 11
![](https://35061f54-a-a28aa00e-s-sites.googlegroups.com/a/nyu.edu/jason_plots/f_con_/fitting-separately/f_con_Fitting_separatelyM11.0.png?attachauth=ANoY7cpkxUyg2cekHQBI-CHRpWunPVHCcopPClvUKCj4FKSM45xnwn4ftIvMX91n30S6Td0GjiAQhGPCCXGw2tJWiUrb8RmLMMsIZVOmhXedWFL7EX7W58X7P30LHbGc-Pwapv6iGnyuzNngtaY1E6SB-3YJqye3iYqU24auWxCW30Hh8VHhbglzCulrWkGioSnDMGAVky4ahdr0QRjFN7CXDjwAgUFlTpmSSN_0zE6lf3APSPCbUmxOH2B-lnFvHnpBMLj4KEvuRN8XGz_RS8PxIx5AYZe9FQ%3D%3D&attredirects=0)

logMh = 11.5

![](https://35061f54-a-a28aa00e-s-sites.googlegroups.com/a/nyu.edu/jason_plots/f_con_/fitting-separately/f_con_Fitting_separatelyM11.5.png?attachauth=ANoY7cqbeC4PNjyBPOAe2HoM6klyiREkc0IeWFcNqjZ6k1-MyY5KTb3jDSg_IeYdrsNDvpB0bgEvB01PXzFaiQAabjlMmv_hJdeBo5T1XqFlOJUB9DEesq8bBIReM2PH7VjChojwz8VBElYjIfnhMDBRpnDOMupIyBh6B8Ha6lMZC1XQNakT04zADrmvt7xk-X3e6dvtUw_k0gLVtRaA9pAWAXysR8_OnAtxORehLNM4jd0L5uZuqNTM5JRGwh4wqJ_KzoeBWQmxXAKMTVTR-nD797lYE0x2Kg%3D%3D&attredirects=0)

logMh = 12
![](https://35061f54-a-a28aa00e-s-sites.googlegroups.com/a/nyu.edu/jason_plots/f_con_/fitting-separately/f_con_Fitting_separatelyM12.0.png?attachauth=ANoY7cpby9Q0XtmpClH42DdzdN1eoZmQyM5jSuEs9kDfrId9vBUhBCD3S8jXXW-JzX3p8l9xCGRDBO9DFPV49gOVm1XsTVOjWZFXxTDoeOurxzvgkR2An17six5wy3zz8J1hux8wn0tAesjVdFYLxbAJjXf1fgri2bqgup5oMEapKijngI__rIvxT65OSb9-NHV3HNhyJ9vuZ2Z-jTgPyuaUFMcnJF4F-jcDSdw4vyGXBCJlpdLnxO7AEP3AH1TePKlLIPUS9WwyBBlXzDcqBPHZlwc_CC83iQ%3D%3D&attredirects=0)

logMh = 12.5

![](https://35061f54-a-a28aa00e-s-sites.googlegroups.com/a/nyu.edu/jason_plots/f_con_/fitting-separately/f_con_Fitting_separatelyM12.5.png?attachauth=ANoY7cq0n4ZU169wWuoobM1vsZ9fabomsibEg8zEq4iauvve3w76NXrhnAomIy9Z79TVnNXJpeyVK6-ZkpZdct-HjQDqTykYfETcMswnqGsQVr2usnM5DzijfHbYFxzJHYoTTHltn_ZQex81t_4FOGN8YTfCV9Xp0F-azi4jltLxAS2ugOKO12bnQRUzVZilWDj3SgwmdpuE1XOsQDTcgp-uD_seEpfUgPEEMlKKT7W9UQsuTRPXEUPhZCjBsXHe0xKiPjjv6yHwATKA9ARiKHWhXwLus82YvA%3D%3D&attredirects=0)

logMh =13

![](https://35061f54-a-a28aa00e-s-sites.googlegroups.com/a/nyu.edu/jason_plots/f_con_/fitting-separately/f_con_Fitting_separatelyM13.0.png?attachauth=ANoY7coAcQ8Fv-rqma4GoqTDNyujZ4RHK-ILF2VsmkZPfKasgfOG6ojFkZ4QapTE4ylnNZe8JYUwZ5Qwre6d8jiCWgqUmtgKGKLt88Ol3bvjkxvMuF17nZsD0dPCejMfA8SVivb8B9D0vxoow4Y5jP_072LfuH77tlqNbEXYgE1r0F2BZhy_spB1ajyPBafMIpEXRIFKEKpxYrnJLQOB2HX7PPmBcdNuvPNqNAjW0iDC8akDZGz9qCgEZZaf6dUZLtU6cNQ-dUdEonDBRbdZB0HJezipCGM5Jg%3D%3D&attredirects=0)


LogM* vs scale factor(Fitting separately):

logMh = 11

![](https://35061f54-a-a28aa00e-s-sites.googlegroups.com/a/nyu.edu/jason_plots/f_con_/fitting-separately/Fitting_separatelyM11.0.png?attachauth=ANoY7codT3hz1jz8w26TiYdu9Du6_xcxCPP2_Tca8hcEqJSs3bmhW0W9rEjRRh79hW2-FnC5JnFsNG4yQZBAfwSIM-w7ZoToycbnhU8noOceKE2GDI4P-lpFCoCQcwxrnimiOX4sk0UkmYk0BWcI7Tob8NcbR6g1fySQuV2xc67p08Gah_uK9W66pmcyPdB2UQG5Fh006jLij-EEQz-5W_Y62ERXcNIIWynyy3Yztl6dBFWzMKxQdTwcHr8GA8R_iAN31nr7iMJr&attredirects=0)
logMh = 11.5

![](https://35061f54-a-a28aa00e-s-sites.googlegroups.com/a/nyu.edu/jason_plots/f_con_/fitting-separately/Fitting_separatelyM11.5.png?attachauth=ANoY7crgxpB1UZhaP4u1rZeT1_mO-y-mhV_Z_UGOfFHG6tds83n_ZGJ0WLDcCR9Di-4SsVgIqOJHI4YbSx7nyC7PNJtfc25vYuJUVgL0gw3TTT10uRGlBAv6AE27tQfvfYNlKVvtJ5HSOMwDrY2UyeNMZkTvp28rvbGwleA5yzQxXOk_D7kIyVbbo8cENnfPs0SdlVP5JekBRPqAwKOT86i98L3ktVjxubn0isZg4R4IFIlNq-4jQ3stA7Dco0N9nbkwGfASErud&attredirects=0)

logMh = 12

![](https://35061f54-a-a28aa00e-s-sites.googlegroups.com/a/nyu.edu/jason_plots/f_con_/fitting-separately/Fitting_separatelyM12.0.png?attachauth=ANoY7cob8-brs5CNohqYSr0MetqGEUaZ9ZLYN3chl1SG09cOORnmsLn-vRs7TRdQCw3iChwZ_PSGoLNpJsT_aXiQQzLw90eIduVFxjQ3Gd1DwWh2BYXtuSdxfrovBAKP_rSVm2xNk_DtPwrRRrLiO5gnM_ldnySX25Fm5y6x5YTeCYXmk6SpDL44nDzFOPS25JTyYltmcy29LEcYyuhfuVdJx5bYUjrJ8na46jA_v-QxEbdaID-X7QoDPF5UEFw3F9UYShoBnc0m&attredirects=0)

logMh = 12.5

![](https://35061f54-a-a28aa00e-s-sites.googlegroups.com/a/nyu.edu/jason_plots/f_con_/fitting-separately/Fitting_separatelyM12.5.png?attachauth=ANoY7cocpYK0TUVgawTj48ZLHCtR6vNnSZNTD7Q4dG1UH6FaJmwaBLj-XaG6Z92CKuRMhYG91x2XQeGfQa145Stic02ptjwytEJxS2TxzsSBqRCjLXhrBRGn2aOGI97DWkSEyTFRAIxijx0bd7FtMrV80HOH6_8ohdT_-oIyK1gmhwBCg49V-Uwt7B_-nkp2SKMOx48Q7ZXG4GSE9QYlnppdBt22o04ZVQO1-11ZeeQWe17LGXhIrZMguUD3VIoGU90HnSwZdRhu&attredirects=0)

logMh=13

![](https://35061f54-a-a28aa00e-s-sites.googlegroups.com/a/nyu.edu/jason_plots/f_con_/fitting-separately/Fitting_separatelyM13.0.png?attachauth=ANoY7cqHTlbVXkn085FFtDh8iH73LiiJ8JbKA21Kno5pwJFgyAiwqD7iNrFsaujsfHldXSnxL1n5vBj7fj0vaeS8Ds2dL6UPsaHueo4cDPPectiFppZ68JNAfJ12PYXVg2cddynQF2zcCMBZbJRxORqND8eqtwm5JoXzTTUsA0kSJOAiIuoYuYb56eqMc-iIwoe6v8ivK3woTSN2eE82XpBsfrSw9N9VuLCW2os4i4ZoS7GLjRwJ5l6A_pvNeOnQuo4Cit1I6zJd&attredirects=0)



The good news is our scatter is still controlled under 0.2 at z=0 and the fitting is good. Meanwhile, our f_con looks similar to Behroozi's f_con.

After that, I try ti fit M11, M11.5, M12 and M12.5 simultaneously and the results are here:



Our f_con vs Behroozi's f_con(Fitting simultaneously):



logMh = 11

![](https://35061f54-a-a28aa00e-s-sites.googlegroups.com/a/nyu.edu/jason_plots/f_con_/fitting_simultaneously/f_con_Fitting_separatelyM11.0.png?attachauth=ANoY7crAfbbh6EM54K5I-GtsuiWqJo_fGwErmu8OFarKgzkPrNE09Tdk2WSxNGKS5D3muqfYmUAmiVouyhJFv53WwgfCBOYYMmHfoVzNqAtxID7VGEULgJJke7by6BAYf0D5jJ9YMQqGlIB8d1pocKfBCJ72bemYQ79JdIrvGAog1-0LhDhxb9atqPH7-lQBN0NepovCnsiUNoDIhGlXhGfWfmguyyG0TMDsG5G6q0ddnAR4_uiqFjfySPLUuN9mxBjYf8-nSWlNHuPT_KkYP-ZfhA-9wQl7cQ%3D%3D&attredirects=0)

logMh = 11.5

![](https://35061f54-a-a28aa00e-s-sites.googlegroups.com/a/nyu.edu/jason_plots/f_con_/fitting_simultaneously/f_con_Fitting_separatelyM11.5.png?attachauth=ANoY7coQBARVFIgM4sF3aFWWxiiqkVMR8SxdTlxUjYBuyfWaOQ0eGz3Dw4B7I8PCUqK-0L6hjSDenlZyk0y9oCNzKOHIK0s2HojR6Y_SLnqaJztWQiE-R-IyS2FxgBuoPVc11JmcNDgwAUEAzeAv4ruKWW-XAej4e7OJ_PANE-cWvzxdmjcuI5iTJho85qW6HosEYZXZ5VJgQVxEtVVwYrfY-qOy5hLIW4CjrsHeha1GzF8a10_IXJy__P2LxIzqOXfAOfVWVwrDncvoPSMwi7aAvoisHcz1og%3D%3D&attredirects=0)
logMh = 12

![](https://35061f54-a-a28aa00e-s-sites.googlegroups.com/a/nyu.edu/jason_plots/f_con_/fitting_simultaneously/f_con_Fitting_separatelyM12.0.png?attachauth=ANoY7crV_VC4IvmygDHh8D6ucxXsXVJhUFEuWmgdIGYiQKub1CJ6K2be_wr8g-WD1sCv05AAjll3mFbLNBdHkVslvp6rUfCQ1-xFhztQ_hkC8mRFTS1mE6eyk23fYN7r8VfLvyNgNGxv_OUkMVRXdHMWELXH6aRhOgXQ1hsJSmK6wjjY-TBBxfjrCU9uMHnYg0pCFGqKc5LZrTRV79KxpH8GZO__BId5QBQ3hE9kfgeGxpOOBPVikeduikhTARR4TnyY-KOxBRwlBMdhFm7-TdE7obSMR-1auA%3D%3D&attredirects=0)

logMh = 12.5

![](https://35061f54-a-a28aa00e-s-sites.googlegroups.com/a/nyu.edu/jason_plots/f_con_/fitting_simultaneously/f_con_Fitting_separatelyM12.5.png?attachauth=ANoY7cpRPCHiPxvcRvU3ngQeJl1ppwriVzja-p-qnPLNbdQsLGorwO1AYnSkx0o0dLq8JXkN5nNpwyuqi7LwM-WOBWFphsHhkuKZKdXQDVDW89dcjEXhstTGTZ9CLvOZqCWMZdkQETe4NkFZ15EpEsmH4QZ6coSOPNwYpMjS2Q0iKDFImq0GjCceRyJGWJ7FyvbwZtsj2qedFduPqQR64qWVyCmePa3lu-JuWqlKxuT7I1mbkAYABvtDIGt1wHGWoyCcQ72OYcfdcwdhdL-o8OO_KqO2cWBaPg%3D%3D&attredirects=0)
logMh =13

![](https://35061f54-a-a28aa00e-s-sites.googlegroups.com/a/nyu.edu/jason_plots/f_con_/fitting_simultaneously/f_con_Fitting_separatelyM13.0.png?attachauth=ANoY7crKkoRmUHie9prIfRV2t4okMAxfG3uLaHX8yfogmZ94fCt7083ULWaqhw7ilERUXfCc7hKvEXc_flMnV3NbATjIJ6x-SgQs9U529RnvG2wJPXMALvAqFu09j-VvS0q61mAMx5IT43pat_xXKQJi4bt976vJBVoDyPFc-Ga6tVGwFdiRQvG5Te56XkwvvSIJcnudS0BrG1IB05efQPP4BN2xvSOKejiZjpQeqKNQiPOip9p8q4FmQluHGv6AcC_xeeN_-JuwWEjjvzNVkq48ZE04QZ2obw%3D%3D&attredirects=0)


LogM* vs scale factor(Fitting simultaneously):
logMh = 11

![](https://35061f54-a-a28aa00e-s-sites.googlegroups.com/a/nyu.edu/jason_plots/f_con_/fitting_simultaneously/Fitting_separatelyM11.0.png?attachauth=ANoY7cq7uWg-ldfnibMeoMjy11LuA8Xcxgwc7uwhf-IiYFnQJJ7ug7wF2lo3V2S9SEM9CqgoLQHhujGLgDBkFLe9c-3Wnn4VGagSM8g_cXfNTPmhb-09oLMILs7jiXRDqdjY1raCiawr4bAzk8GJjTadZKNDx_A5uqssaS_IQCtUYbzcrzZGDhmeu-vSDvRWtNpQy4vyXv5COdolhAw9iKaCXhJbXm9JxW1RztevhqqO847rYNafmMkRgUbvxBQHalBJLRha-ZJ0ELZEEeDgnQwDYAO2mXfTAg%3D%3D&attredirects=0)

logMh = 11.5

![](https://35061f54-a-a28aa00e-s-sites.googlegroups.com/a/nyu.edu/jason_plots/f_con_/fitting_simultaneously/Fitting_separatelyM11.5.png?attachauth=ANoY7coPmFt3NLkbEpnkY0wZvhYXTAemP6WYEiJohr9IP5sHEyNanVau_JStLlEJHFqc72MvGYPxs1X28k5wIVHMRW3-EblZJoWNIeDumsHfZzZsFeggemQ-hlJWHGTwBOc5bVCgQEw7axaVWC-bG47Ls55U1pwzcsp5JZQuUD9P2FKj_PirCWn0su0ttdoNilzVLaC7SCcVNMuglUH612m-WxqKYFzwTKn16FzfCmAEusvJyKRHv3j-9f-iBzahhHumhf4YA5lWqPfOjWxP8USKOoLQ2ULoRw%3D%3D&attredirects=0)

logMh = 12

![](https://35061f54-a-a28aa00e-s-sites.googlegroups.com/a/nyu.edu/jason_plots/f_con_/fitting_simultaneously/Fitting_separatelyM12.0.png?attachauth=ANoY7cqMhn8Cp8RJnLIH18i3YWx93udQI4V9AQfAF9Tunb_2drdh7An8vqaJIGNRIi_pWojs2wUgtkCgYQsOcwsjNBROjaeHh5_VuXFn7oI2J-L9C-FOf8_a9VJizdbBWydNm2RT62vU3bG96dKYkzBDuHeht2FmY8KFtRkzTDJMVuWTNlOXqClXhStd_DWZp6g__YBu0gcpOVS8_Z2JhkWSAQai9RCociDCHsAJjtSuz_9axhwOpBys7ddPZ5yIoB1P469N_eSGdMhQfU-aZIeMTA4Ne7349Q%3D%3D&attredirects=0)

logMh = 12.5
![](https://35061f54-a-a28aa00e-s-sites.googlegroups.com/a/nyu.edu/jason_plots/f_con_/fitting_simultaneously/Fitting_separatelyM12.5.png?attachauth=ANoY7cp3QTbtaHUExRqtITDAgdQkPwWuBDrqThygiXZCfmkRlCeCiTUAR6ApuL4i7xm5cZTCzYYdiL5QYLucW97hCLU2MEgj3DWDs0p6h-dXuV7OnexVnVTrNQF-aP8dfUWnsphznoFga0zGoEInHMpqzLnPX05IHz1WCMYCD-WSVDvRRcU42FHosyijn09sI0CSF-LPSaUiSrLLhutDgewTZHYAFiglv0vTa28WHitCutOs4e4Ov7Emd6Opqrbm13qovMgdjKrPCR0bSlzPSt_P0D2IXcHITg%3D%3D&attredirects=0)

logMh=13

![](https://35061f54-a-a28aa00e-s-sites.googlegroups.com/a/nyu.edu/jason_plots/f_con_/fitting_simultaneously/Fitting_separatelyM13.0.png?attachauth=ANoY7cpxb_Uasn1CTx9wOcX1nitBTcTVBtubDc7eqc7Sng-x4wJj0kNnAwBzteakMEO_5bZgo12uBQtFQCCzt7ZSmwZbPEugarbMCwTMwjAnlNwlmjaekWeZsijCxR-QlX0AlLgkqoZ6FmbOa72xabKNUfGxb3p4fUcK1AzMnv5q7dB75ufU57hWkflfwUXQeMcQTKuzhGT6O-ZUQmQaFzf_RJQwwdsnOXQwTJTUt6ZBt7O7BRjO3Ug0A9-h9BB6U0lvbVQxe_hwt8IP28NZakTMIfCOPjeMag%3D%3D&attredirects=0)

As for fitting simultaneously, the good news is our scatter is controlled under 0.2 at z=0. But the fitting result is not very good.

Also, I add one MCMC plot for fitting simultaneously by using the new model, which shows the posterior probability vs fitting parameters(include scatter and chi-squared).

Triangle_plot

![](https://35061f54-a-a28aa00e-s-sites.googlegroups.com/a/nyu.edu/jason_plots/f_con_/fitting_simultaneously/triangle.png?attachauth=ANoY7crKdw0LufPcVTrhTVHg1SLqtwirSvPqWOIbTzjQAKvP8mZ_zW2d3u0p_r7mNXG6HI-_0d63xjBMkcYsVXti5AoWYy5f5llT-8MDLKWLzzFsQ3xWKR-iAwdWlF2KcesddEcpCPFZ4erFSlEyUUOc17grbrW5SZHs4Bair2vEPuRL10dKPL50ZDwa-j6CRLvVU0AEWYGGrj_ym4MSWrFVqDTi0Ym69GCi9RLTg8hgVWdCB_lm4fyY6Imyp1Vj-fq9-RggVjrX&attredirects=0)
Finally, my conclusions are:


* Both the old and the new model can control scatter under 0.2dex at z=0.

 

* Both models works well for fitting separately. But the behavior of the new f_con is better at big t(small z).

 

* The performance of the two models when fitting simultaneously need to be improved.

 

* When log[Mh] reaches 13, both of the two models work bad.


* A possible way to improve the performance if fitting simultaneously is to run a longer MCMC chain, then find the set of the parameters with the smallest chi-squared.