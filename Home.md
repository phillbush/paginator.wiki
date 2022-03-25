# PAGINATOR(1)


## NAME

paginator - X11 desktop pager 

## SYNOPSIS

**paginator** [**-iw**] [**-c** _corner_] [**-g** _geometry_] [**-l** _layout_] [**-o** _orientation_] 

## DESCRIPTION

**paginator** is a desktop pager for X11 that provides to the user a GUI interface to change the current desktop or the current window with mouse's button 1. 

The options are as follows: 
* **-c** _corner_ 

  Specify the corner of the pager in which the first desktop should be placed. The argument for this option must be **TL**, **TR**, **BL**, or **BR** (top-left, top-right, bottom-left, or bottom-right, respectively). If not provided, the starting corner will be top-left. 
* **-g** _geometry_ 

  Specify a size for the pager window. The argument for this option must be a geometry specification recognized by _XParseGeometry_(1) If not provided, the window size will be computed from the pager layout, the number of desktops and the size of the screen. 
* **-i** 

  Draw window icons on the pager. 
* **-l** _layout_ 

  Specify the layout of the pager. The argument for this option must be in the format _NCOLS_x_NROWS_, where _NCOLS_ is the number of columns in the pager, and _NROWS_ is the number of rows in the pager. If not specified, the number of columns will be 2, and the number of rows will be computed from the number of desktops. 
* **-o** _orientation_ 

  Specify the orientation of the desktops on the pager. The argument for this option must be **H**, or **V** (horizontal or vertical, respectively). If not provided, the starting corner will be horizontal. 
* **-w** 

  Start in the withdrawn mode. This makes **paginator** work like a dockapp. 

**Paginator** only works in cooperation with EWMH-compliant window managers. In particular, with window managers which set the \_NET\_CLIENT\_LIST\_STACKING and \_NET\_NUMBER\_OF\_DESKTOPS properties. 

## RESOURCES

**paginator** understands the following X resources. 
* **paginator.activeBackground** 

  The color of the background of the active window. 
* **paginator.activeTopShadowColor** 

  The color of the top 3D shadow of the active window. 
* **paginator.activeBottomShadowColor** 

  The color of the bottom 3D shadow of the active window. 
* **paginator.background** 

  The color of the background of the desktops. 
* **paginator.inactiveBackground** 

  The color of the background of inactive windows. 
* **paginator.inactiveTopShadowColor** 

  The color of the top 3D shadow of inactive windows. 
* **paginator.inactiveBottomShadowColor** 

  The color of the bottom 3D shadow of inactive windows. 
* **paginator.orientation** 

  The orientation of the desktops on the pager. Its value must be **Horizontal** or **Vertical**. 
* **paginator.numColumns** 

  The number of columns in the pager. 
* **paginator.numRows** 

  The number of rows in the pager. 
* **paginator.shadowThickness** 

  Thickness of the 3D shadow effect, in pixels. 
* **paginator.selbackground** 

  The color of the background of the active desktop. 
* **paginator.separator** 

  The color of the separator between desktops. 
* **paginator.startingCorner** 

  Specify the corner of the pager in which the first desktop should be placed. The argument for this option must be **TopLeft**, **TopRight**, **BotomLeft**, or **BotomRight**. 

## ENVIRONMENT

The following environment variables affect the execution of **paginator** 
* **DISPLAY** 

  The display to start **paginator** on. 

## SEE ALSO

_X_(1) 
