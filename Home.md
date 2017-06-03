The formula for the new f_con is:

F_con = f0*(Mh)^A1*(Ms)^A2*(1+z)^A3  for z>1 

F_con = f0*(Mh)^A1*(Ms)^A2*(1+z)^A3*(EXP[-(z-zt)^2/zs])  for z<=1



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



logMh = 12


logMh = 12.5


logMh =13




LogM* vs scale factor(Fitting separately):

logMh = 11



logMh = 11.5




logMh = 12




logMh = 12.5



logMh=13






The good news is our scatter is still controlled under 0.2 at z=0 and the fitting is good. Meanwhile, our f_con looks similar to Behroozi's f_con.

After that, I try ti fit M11, M11.5, M12 and M12.5 simultaneously and the results are here:



Our f_con vs Behroozi's f_con(Fitting simultaneously):



logMh = 11



logMh = 11.5



logMh = 12



logMh = 12.5



logMh =13




LogM* vs scale factor(Fitting simultaneously):
logMh = 11



logMh = 11.5



logMh = 12



logMh = 12.5



logMh=13


As for fitting simultaneously, the good news is our scatter is controlled under 0.2 at z=0. But the fitting result is not very good.

Also, I add one MCMC plot for fitting simultaneously by using the new model, which shows the posterior probability vs fitting parameters(include scatter and chi-squared).

Triangle_plot






Finally, my conclusions are:



# Both the old and the new model can control scatter under 0.2dex at z=0.

 

# Both models works well for fitting separately. But the behavior of the new f_con is better at big t(small z).

 

# The performance of the two models when fitting simultaneously need to be improved.

 

# When log[Mh] reaches 13, both of the two models work bad.




