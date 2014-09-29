# Webinterface creation
The web interface consists of a series of .php pages located on the Raspberry-Pi web server. Allthough php is used, no knowledge of php is required to setup any page. Preprogrammed shortcut commands ensure all pages have the same look and actual programming is required. A LaTeX like source file must be created which renders to a beautiful page when executed.

For example:

A menu consisting of:
```
begin_menu();

	begin_menu_collapsible("Central","central");
		add_menu_item("Light","central_light","light_light.png");
		add_menu_item("Shading","central_shading","fts_sunblind.png");
		add_menu_item("Indoor climate","central_indoor","sani_heating.png");
		add_menu_item("Weather","central_weather","weather_cloudy_light.png");
		add_menu_item("Energy","central_energy","measure_power_meter.png");
	end_menu_collapsible();
	
	begin_menu_collapsible("First Floor","firstfloor");
		add_menu_item("Living","firstfloor_living","scene_livingroom.png");
		add_menu_item("Hallway","firstfloor_hallway","scene_hall.png");
	end_menu_collapsible();
	
end_menu();	
```

and an article with the following code:
```
begin_article($page_class);
	add_header("Living","scene_livingroom","living.measurements.temperature");
	begin_collapsible("light",false);
		begin_controlgroup();
			add_button("living.scenes","0","Dinner");
			add_button("living.scenes","1","Company");
			add_button("living.scenes","2","TV");
			add_button("living.scenes","3","Lights off");
		end_controlgroup();	
		begin_group(2);
			add_switch("living.lights.spots_kitchen","Kitchen spots");
			add_switch("living.lights.light_dinnertable","Dinner table");
		end_group();
		begin_group();
			add_dimmer("living.lights.light_tv","TV lights");
		end_group();
	end_collapsible();	
	
	begin_collapsible("Shading",true);	
		begin_group();
			add_shade_control("living.windows.back.shading","Back");
		end_group();
	end_collapsible();
end_article();
```

Will become something like this:
![Screenshot](https://raw.githubusercontent.com/BrechtBa/knxcontrol/master/data/Screenshots/example.png)