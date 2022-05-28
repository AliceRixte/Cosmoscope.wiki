Drawing a circle  of radius 0.5 of 100 points 

````
time{
  t = time[-1].t
  circle;
  t += 1;
  
}

circle{
  pos.r = 0.5;
  pos.th = t / 100;
  draw = 1;
}
````