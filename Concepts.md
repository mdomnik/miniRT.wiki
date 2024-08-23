# CORE CONCEPTS

## Camera

`near_plane` and `far_plane` - determine the zone, objects within which would be rendered, objects outside are ignored

![Near and Far Planes](https://doc.stride3d.net/4.0/en/manual/get-started/media/camera-position.png)

---

`OnUpdate(time_t ts)` - function that will control movement of the camera independent of frame-rate.

`OnResize(int nw, int nh)` - function that will control re-rendering of the image on resize event.

# BONUS CONCEPTS

# ABOVE AND BEYOND CONCEPTS

- Ray Marching