---
layout: post
title:  "Tickling the Buddhabrot"
---

Recently, I was interested in the math behind the [Mandelbrot set](https://en.wikipedia.org/wiki/Mandelbrot_set), a famous example of beauty in mathematics. As with many fractals, the rules behind it are actually quite simple (if you've ever done math with complex numbers, which I realize many people haven't). For a complex number c, you just repeatedly apply the transformation f(z) = z^2 + c, starting at z = 0. For some values of c, the trajectory of z quickly zooms off towards infinity. For others, it stays near the origin of the complex plane, and this defines the Mandelbrot set. The border of the Mandelbrot set is where the magic happens. Trajectories for some values of c can bounce around the origin for thousands of iterations before blowing up, and tiny changes can lead to drastically different behavior. This is because the boundary is a fractal curve, like an infinitely jagged coastline.

But what do those trajectories actually look like? If you were to sample a large number of points from near the boundary of the Mandelbrot set and make a histogram of the pixels in an image where they spend time on trajectories that escape the set, you'd see a striking image emerge that resembles a seated Buddha. These "Buddhabrot" images can take a lot of computing power to render, since they involve sampling many points and running many iterations.

My idea was to make an app for manually sampling points to reveal the Buddhabrot - I think of it as tickling the edge of the Mandelbrot set. Each image generated is totally unique, depending on where the user decides to sample from. You can also see points from each trajectory flash on screen, sometimes producing spiraling patterns as they escape. Here's an example of an image I generated:

![A Buddhabrot image made by hand-sampling points in the app, in blue, red and yellow layers](/assets/img/buddhabrot.png)

To add some color, I've divided trajectories into three layers. By default, blue points take less than 100 iterations to escape, red points take 100-1,000 iterations, and yellow take 1,000-10,000. All of these settings are adjustable, along with the size and brightness of points.

Try it at [elibpollock.com/buddhabrot](/buddhabrot/), or see the code on [GitHub](https://github.com/elipollock/buddhabrot).
