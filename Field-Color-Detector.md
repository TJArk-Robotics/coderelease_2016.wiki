##Here are image processing steps: 
 
***
a. Convert every frame of image to HSV color Space.
**                                         Fig. 1 Image of Field:                            **
    
![Image of Field](https://github.com/TJArk-Robotics/coderelease_2016/blob/master/Image%20of%20field.png "Image of Field")
***                                                  
b. Find histogram of S channel.  
**Fig. 2 Typical S channel histogram**
      
![Typical S channel histogram](https://github.com/TJArk-Robotics/coderelease_2016/blob/master/Typical%20S%20channel%20histogram.png "Typical S channel histogram")   
***
c. Using GMM algorithm fit the histogram.   
**Fig 3. Fit with GMM (K = 3)**  

![Fit with GMM (K = 3)](https://github.com/TJArk-Robotics/coderelease_2016/blob/master/Fit%20with%20GMM%20(K%20%3D%203).png "Fit with GMM (K = 3)")    
***
d. As we know, for green color, S-channel should be greater than 100, so we choose the wave with a peak greater than 100 as potential green seeds.   
**Fig 4. Potential Green Seeds**   

 ![Potential Green Seeds](https://github.com/TJArk-Robotics/coderelease_2016/blob/master/Potential%20Green%20Seeds.png "Potential Green Seeds")   
***
e. For potential green seeds, we fit its H-channel with GMM.    
**Fig. 5 Fit H-channel with GMM**  

![Fit H-channel with GMM](https://github.com/TJArk-Robotics/coderelease_2016/blob/master/Fit%20H-channel%20with%20GMM.png "Fit H-channel with GMM")   
***
f. We choose the wave with the highest peak as green seeds, and we get green threshold in HSV color space.     
**Fig. 6 Green parts on field**    

![ Green parts on field](https://github.com/TJArk-Robotics/coderelease_2016/blob/master/Green%20parts%20on%20field.png "Green parts on field")   
***