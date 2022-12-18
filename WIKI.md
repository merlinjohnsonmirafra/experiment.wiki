# **UVM Framework**    

Advanced verification methodologies like UVM (Universal Verification Methodology) enable higher level efficiency and re-usable structure. However many product teams do not take such productivity and quality benefits because they overestimate the ramp-up time required to introduce UVM. In order to increase the time-to-productivity Mentor Graphics created a framework. The so called UVM Framework provides a set of common UVM based testbench building blocks that are ready to use without the necessity of detailed UVM knowledge.  

![image](https://user-images.githubusercontent.com/110484152/208282524-1179c845-2879-43a1-a108-284c0f9f4b4e.png)  

                                                  Fig 1: UVM Framework    

















## YAML  

**Rules for Creating YAML file**  

When you are creating a file in YAML, you should remember the following basic rules −

* YAML is case sensitive

* The files should have .yaml as the extension

* YAML does not allow the use of tabs while creating YAML files; spaces are allowed instead

**Basic Components of YAML File**  

The basic components of YAML are described below −

* Conventional Block Format  

This block format uses hyphen+space to begin a new item in a specified list. Observe the example shown below −  

* Inline Format  

Inline format is delimited with comma and space and the items are enclosed in JSON.   

* Maps  

A map is a collection of key->value pairings. You may be familiar with these if you’ve ever worked with Python dictionaries or HashMaps in other languages. Each key must be unique, values can be anything, and ordering does not matter.  

![image](https://user-images.githubusercontent.com/110484152/208282091-5d1b5fdc-4de5-4d58-8ce7-3b0cb81786a5.png)    

                                                  Fig 1: Maps  

This is a simple map that represents a person’s name and age. There are two keys (name and age), and each maps to a particular value.  

* Lists   

A list is a sequence of ordered values. Arrays in many programming languages are implementations of lists.  

![image](https://user-images.githubusercontent.com/110484152/208282143-bb21d7b5-f692-4702-9289-91bbaaed25d5.png)  

                                                   Fig 2: Lists  

* Indentation  

Indentation is used in YAML to create nesting, or parent/child relationships. This is similar to how scoping works in Python. For example we can define a complex “user” data structure using indentation to neatly organize each field:  

![image](https://user-images.githubusercontent.com/110484152/208282189-593ab365-f851-41bc-95b6-edfa474fb22e.png)  

                                                    Fig 3: Indentation   












  