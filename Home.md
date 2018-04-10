https://github.com/taiwanese-work-in/singapore/wiki

http://studyhost.blogspot.tw/2017/01/aspnet-web-4-vuejsdatabinding.html

http://studyhost.blogspot.tw/2017/01/aspnet-web-6-vuejs.html

http://studyhost.blogspot.tw/2017/01/aspnet-web-7-vuejs.html

http://blog.xuite.net/aliceyeh2002/coding/480044987

http://blog.kkbruce.net/2013/05/aspnet-mvc-quickly-generate-sitemap-packet-mvcsitemapprovider.html#.WXF4AoSGPIU

https://dotblogs.com.tw/wasichris/archive/2014/11/22/147392.aspx



http://exile1030-blog.logdown.com/posts/110352-aspnet-mvc-mvcsitemapprovider-dynamicnodeprovider-problem

https://social.msdn.microsoft.com/Forums/zh-TW/da8393aa-e434-4401-aa4a-ebb2a95a5d79/node?forum=236



mouseClicked : function(mouse){
			var canvas = document.getElementById("myCanvas");
			var context = canvas.getContext("2d");

			// Map sprite
			this.mapSprites.src = "http://localhost:8080/static/img/CareQuality_CA_body.19987fe.png";
			context.drawImage(this.mapSprites,0,0);

			var Marker = function () {
				this.Sprite = new Image();
				this.Sprite.src = '';
				this.width = 12;
				this.height = 20;
				this.xpos = 0;
				this.ypos = 0;
			}

			// Get corrent mouse coords
			var rect = canvas.getBoundingClientRect();
			var mouseXPos = (mouse.x - rect.left);
			var mouseYPos = (mouse.y - rect.top);

			console.log("Marker added");

			// Move the marker when placed to a better location
			var marker = new Marker();
			marker.xpos = mouseXPos - (marker.width / 2);
			marker.ypos = mouseYPos - marker.height;

			this.Markers.push(marker);

			// Draw map
			// Sprite, X location, Y location, Image width, Image height
			// You can leave the image height and width off, if you do it will draw the image at default size
			context.drawImage(this.mapSprites, 0, 0);

			// Draw markers
			for (var i = 0; i < this.Markers.length; i++) {
				var tempMarker = this.Markers[i];
				// Draw marker
				context.drawImage(tempMarker.Sprite, tempMarker.xpos, tempMarker.ypos, tempMarker.width, tempMarker.height);
				console.log(tempMarker);
			}
		},



