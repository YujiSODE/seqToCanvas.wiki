# rectangularSpiral20210206
![rectangularSpiral20210206](https://user-images.githubusercontent.com/19919184/107116599-bfbbec80-68b7-11eb-91e5-2222279ce657.png)
![rectangularSpiral20210206_300x300](https://user-images.githubusercontent.com/19919184/107116603-c5193700-68b7-11eb-9fb1-6af75f81a939.png)

Designed by Yuji Sode on [2021-02-06]  
[`seqToCanvas/seqToCanvas.js`]

<details>
	<summary><b>Description</b></summary>

    //rectangularSpiral20210206.js
    //rectangular spiral
    var c=window.document.getElementsByTagName('canvas')[0].getContext('2d'),dw=c.canvas.width/100.0,dh=c.canvas.height/100.0,i=0,n=10,dx0=90,dy0=90,dx=dx0/20,dy=dy0/20,x0=5,y0=5;
    //
    c.beginPath();
    c.strokeStyle=`#00ff`;
    c.lineWidth=1;
    //
    c.moveTo(x0*dw,y0*dh);
    while(i<n){
    	c.lineTo((x0+dx0)*dw,y0*dh);
    	c.lineTo((x0+dx0)*dw,(y0+dy0)*dh);
    	c.lineTo((x0+dx)*dw,(y0+dy0)*dh);
    	c.lineTo((x0+dx)*dw,(y0+dy)*dh);
    	//
    	x0+=dx;
    	y0+=dy;
    	dx0+=-2*dx;
    	dy0+=-2*dy;
    	i+=1;
    }
    c.stroke();

</details>