# Issues
Like there will be with any project, there were issues with completing this. 
* One of the most noticable issues is that there was no library to work with off this sensor, making it hard to decide how to approach the best way to use the sensor. 
* The standard value that the Analog output from the sensor gives a value based on volume, if there is no noise it gives one but when noise is picked up, it can go above or below this value. 
* The sensor has variable sensitivity which is nice for making it harder to detect certain sounds, but it made it very hard to determine where the sweet spot was. I found the sweet spot to be around 500, but if it was lower it didn't always pick up the wanted sounds, higher and the value had too much variability. 
* The code that I did find and use was complex code with syntax I haven't seen for Arduino. It took some time to try and understand the code but once thats done, it makes sense and a deeper understand of the Arduino board is gathered which will help for future projects.
* The source of sound, in this case music on my phone, must be fairly close to it for accurate results, if the goal is just picking up a general sound, it works at a good distance away. 

## Results and Demo
The results for this project I believe were quite good. While not perfect, the lights were able to flash and change colors in a manner that resembled the rhythm and beat of the song quite well. Below I'll put a photo of what the sensor outputs before the frequency calculator is tossed in and what it outputs with the frequency calculator. 




![](https://lh3.googleusercontent.com/zLXndL-2ELiUBfgYubRmtLUqoCa1phdeYRWAjXjW3pmxgNcIN2W3IZrAnlyYP2tUFwdXUPQ_ZgFR-yUFpnVlHKXvmdXa0iHXqeSWRDM0iUL2O9IqzOA5-aaqdC74OCgviqB0bnqECRcILNwZBYNbAo_DXm2_rCkx4Kz6I0TagONBObq0sDFiL-tzE-OE5oRwsNw3gCFnDkhY7QB6p90cABelzKqPsHfFkmLP396PnYc0j_g8-TRlqsT8XyP25yhnPrdPk94OUFbLElZ-L4GHHaEwYzKAfiMpPw7fgvHvseAojtEFUzzKty4IxgxC0t30I1sZU0fKQGi_aO02_UvQrIfe8rf5hjWSxtfALqk2ZpBXFVWw3qp6msrBTvqYncl3RqSjSrzp7oKMM6CK25kcu8KcgiC-phjrS6E9SUh_ZFGfEvnwOEbJsLDxLQRN2S90N4i4CMjQagFwU1DqC6_tybIYZr5LoFgyV0x7LmR9SG8FJYE9Jy43jHoQF11SpGrdONiq9ujqAb1oeMIAaLHWngGMfEqr40rNYdUe2cSZBlW2QYMGeGqg5itGYbQfExvEWmeCm1pXn7GxUb4P5mFWBXTHxR7ZsUqmM5Qq088M8VbPDVh5-DF4=w1749-h949-no)
Serial Monitor with no calculator just outputting the sensors standard output. 

![](https://lh3.googleusercontent.com/WK2m0XV9FRx9qyg6fQ4f-MhU8Fxje6WDZ1eh0DC3VqWbxUz0NV6nA4G1TKY44bjwA45b_FfQM9jATJUbmbP_59LnulOWbST8DSJlOQAsYr93RJl4hJLfehK43AZqv38dplCvmB-sW57WCJSBKAVhj4BSzF8goCmQZCgOyjR0GED5VwayumDw7xJVaT7nRDi4gqWMZjnVF6K5L6X0eZQTaoNSpdMfYxWWq08b9PdYyCppaUjHJ7eXUKaHm84suqTryLpWte5HVeQV25odOHsZvLh7l0bGYfKUf_oHXXBpwZGDqdvC4c_hTjeC4uRGnHWTvLiha3oJAwewffKa2vXcWAfxddOq082I8zJah2_odbDJrnSvSuG3WBMVDf-Za0IOlWObJBjVLeAH9u7phAlyFq3r2RaJEtMyozXIoEq6lfPjDOSaSlGudvHSwau2VlLCB5HcFLkzfm8yMxqax5J2Hpm3IBybeXDBepofTlbDpe_wcUnQlvy7SKoANTDKEqSb38vY9itwQlXgwmY_A4qqE9ZLxuSmn0xt2vZioVEsdzE88UIrEI5QuwSA4sazlLwzftrE2nw2lYjGtKSZIWx5ej9Mx7LIxZ20VI00RVSvDMp37TVC=w1769-h949-no)
Serial Monitor with Frequency calculator.

Here is a video of the Final project in action!
[Video!](https://youtu.be/-63E2hxboks)
Excuse the poor quality, my computer doesn't record at a high level. 

