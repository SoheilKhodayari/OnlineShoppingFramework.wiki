#OnlineShoppingFramework wiki 
- Developed by C#.

This framework is still under development.
More documentation will soon be added.

- Framework Class Diagram
![class diagram](http://uupload.ir/files/o3fl_onlineshoppingframework.jpg)



# Framework Usage Instructions
In this section, we will walk through all classes as well as interfaces and see how to use each one. 

## 1) ItemSpec Class
An ItemSpec is used as a result of doing a commonality analysis so as to make it possible to have dynamic properties for items of different categories on an online shopping system. It is basically a dictionary holding each essential item-specific property as needed.
The following codes demonstrates how to use it:
            
`            
            // Create, then add property
            ItemSpec mLaptopItemSpec = new ItemSpec();
            mLaptopItemSpec.addPropertyIfNotExists("CPU", "Core i7");
            mLaptopItemSpec.addPropertyIfNotExists("RAM", "DDR3 8M");

            // Add all properties on creation
            Dictionary<string,Object> properties = new Dictionary<string,Object>();
            properties.Add("CPU", "Core i7");`
            ItemSpec mLaptopItemSpec = new ItemSpec(properties);

`







