Saya tidak pakai PictureBox setelah membaca artikel ini: https://web.archive.org/web/20090918154059/http://www.bobpowell.net/picturebox.htm

Disarikan sebagai berikut:

1. The PictureBox control is for displaying images. It is not a handy placeholder for a graphics surface.

2. The PictureBox refreshes itself by drawing the System.Drawing.Image based object stored in it's Image property. If there is no image, it will show the background colour.

Alasan selanjutnya terdapat pada paragraf berikut (masih dari artikel yang sama):

> If you just want to draw something in one place, draw it on the form by responding to the Form.Paint event. If you want a handy placeholder for a graphic that works within a set bounds, use a Panel control and service it's Paint event.