# Webinterface creation
The web interface consists of a series of .php pages located on the Raspberry-Pi web server. Allthough php is used, no knowledge of php is required to setup any page. Preprogrammed shortcut commands ensure all pages have the same look and actual programming is required. A LaTeX like source file must be created which renders to a beautiful page when executed.

For example:

```
begin_article('Living room','living.measurements.temperature');
    begin_collapsible();
        begin_group(2);
            add_light(living.lights.dining_table);
            add_light(living.lights.tv);
        end_group();
    end_collapsible();
end_article();`
```
Will become something like this:
![Screenshot](https://raw.githubusercontent.com/BrechtBa/knxcontrol/master/data/Screenshots/example.png)