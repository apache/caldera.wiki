A fact is an identifiable piece of information about a given computer. Facts are directly related to variables, which can be used inside abilities. 

Facts are composed of a:
* **property**: a 3-part descriptor which identifies the type of fact. An example is host.user.name. A fact with this property tells me that it is a user name. This format allows you to specify the major (host) minor (user) and specific (name) components of each fact.
* **value**: any arbitrary string. An appropriate value for a host.user.name may be "Administrator" or "John". 
* **score**: an integer which associates a relative importance for the fact. Every fact, by default, gets a score of 1. If a host.user.password fact is important or has a high chance of success if used, you may assign it a score of 5. When an ability uses a fact to fill in a variable, it will use those with the highest scores first. 
* **blacklist**: either 0 or 1. 0 means the fact can be used, 1 means that the fact is blacklisted - or that it cannot be used at all. This is a simple way to handcuff CALDERA. For example, if you blacklisted the fact host.ip.address 192.168.1.215, this means that CALDERA cannot laterally move or collect any information about that address. If you blacklisted the host.user.name of Administrator, it could not use that user name inside any ability. 

As hinted above, when CALDERA runs abilities, it scans the command and cleanup instructions for variables. When it finds one, it then looks at the facts it has and sees if it can replace the variables with matching facts (based on the property). It will then create new variants of each command/cleanup instruction for each possible combination of facts it has collected. Each variant will be scored based on the cumulative score of all facts inside the command. The highest scored variants will be executed first. 

A fact source is a collection of facts that you have grouped together. A fact source can be applied to an operation when you start it, which gives the operation facts to fill in variables with. Fact sources can be created manually by updating the facts.yml in the Stockpile plugin.

***

[What is an adversary?](https://github.com/mitre/caldera/wiki/What-is-an-adversary%3F)