A few collected tutorials and documentation links that are related to this project.

# Jinja2 Tutorials

## [TTL255 Przemek Rogala's Jinja2 Tutorial, 6 blog posts](https://ttl255.com/jinja2-tutorial-part-1-introduction-and-variable-substitution/)

A very good tutorial showing how to call Jinaj2 from Python to create config files for network devices. This tutorial inspired me to look at using Jinja2 outside of Home Assistant Templates and Ansible. 

### TL;DR - I just need an example

To see how straightforward Jinja2 templating can be, look at this [single file, self contained Python example](https://ttl255.com/jinja2-tutorial-part-1-introduction-and-variable-substitution/#var-sub-ex-python). The template, the input data, and the code are in a single short Python script.

* [GitHub Source for blog posts](https://github.com/progala/ttl255.com/tree/master/jinja2)
## Coding networker tutorial


* Blog post [Configuration generator with python and Jinja2](https://codingnetworker.com/2015/09/configuration-generator-with-python-and-jinja2/) 
* Code that reads JSON parameters and a template: https://github.com/hoelsner/python-script-examples/blob/master/config-generator-with-python-and-jinja2/json_based_config_generator.py 

This looks like an updated/alternate version of TTL255's Jinja2 tutorial above 

Same repo, this looks useful for defining custom Jinja2 functions (filters):  This could be useful for simplifying the templates.

* [Custom filters for a Jinja2 based config generator](https://codingnetworker.com/2015/10/custom-filters-jinja2-config-generator/)
* Code: https://github.com/hoelsner/python-script-examples/tree/master/config-generator-with-custom-filters 