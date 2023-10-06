Welcome to the prep_iamip2_forcing wiki!

# How to download the atmospheric forcing dataset for the IAMIP2 projection runs

If you are an NCI user, the dataset is available at `/g/data/ks32/CLEX_Data/CMCC-ESM2_EC-Earth3_SSP126_SSP585_JRA55-do_IAMIP2_pro/v1-0` or `g/data/ks32/CLEX_Data/EC-Earth3_SSP585_JRA55-do_IAMIP2_pro/v1-0`.

If you are not an NCI user, you can download the dataset using `wget`. Below is an example for the EC-Earth3_SSP585 case (provided by Paola):

`wget -nc -r -l2  -e robots=off -A.nc  https://dapds00.nci.org.au/thredds/catalog/ks32/CLEX_Data/EC-Earth3_SSP585_JRA55-do_IAMIP2_pro/v1-0/friver/catalog.html`
 
Using “-np” to avoid parent directories causes issues. Using “-nd” works but chucks everything in the directory you are in, so probable not a good idea if you’re trying to get the entire dataset. If you keep the directories you’ll have 
 
dapds00.nci.org.au/thredds/
 
and under this, two subdirs
 
catalog/    fileServer/
 
fileserver is the one with the files, eventually!
 
If you want all the variables you use:
 
`wget -nc -r -l3  -e robots=off -A.nc  https://dapds00.nci.org.au/thredds/catalog/ks32/CLEX_Data/EC-Earth3_SSP585_JRA55-do_IAMIP2_pro/v1-0/catalog.html`
 
Apart from stopping at the v1-0 folder, I’m also changing the -l flag from 2 to 3 that’s how deep into the directory tree you need to download.
 
-r  - recursive
-nc stands for no-clobbering used in conjunction with -r will avoid existing files to be overwritten, 
-l2 or -l3 is the maximum level of  recursion , if you don’t use it, it will still download the files you want first, but it will scan the entire catalogue for some weird reason and you might end up with a huge amount of files you don’t want
-e robots=off to disable robots
-A.nc will download only “.nc” files