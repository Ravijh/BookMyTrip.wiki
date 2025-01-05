* Context => The circumstances or facts that form the setting for a statement, event or idea. 

 • For understanding the Business Domain it is a MUST that IT teams understand the business context

* To gain knowledge of the domain one MUST understand the language used by the domain experts
* Domain Driven Design suggests setting up a common language within each business context; this language is used by ALL stakeholders
1. IT Teams MUST learn business language
2. Confusion caused by translation between domain & IT
3. DDD suggests creation of common language that MUST be used by all stakeholders

DDD suggests setting up a common language (set of terms) within each business context
Ubiquitous = Constantly encountered or seen 

![image](https://github.com/user-attachments/assets/45052045-28d6-4bbd-84e4-d8585a97d902)
![image](https://github.com/user-attachments/assets/ef6c2c48-da3c-4f6b-b478-0a03c119e834)

* BOUNDED CONTEXT => Ubiquitous Language helps in breaking the business context into smaller parts; in DDD these smaller parts are referred to as the
Bounded Context

* UL evolves over a period
• UL may be managed on any knowledge collaboration platform
• UL MUST be used in all form of communication & code

![image](https://github.com/user-attachments/assets/c36c840f-2ed2-4299-b73c-810d7d48c131)

![image](https://github.com/user-attachments/assets/d00c202f-7332-42cf-a5dd-7b9c3812b8e4)

![image](https://github.com/user-attachments/assets/8b6a3407-845e-476d-83e9-38842954a14b)

* DDD addresses the problems with common domain model by breaking the domain into independent parts referred to as the Bounded Contexts

* BOUNDED => Limited to Within some kind of boundary

* Independent => Free from outside control Not dependent on another entity

Characteristics of Bounded Contexts
1. Each BC represented with its OWN domain model
2. Domain model built for a BC applicable ONLY within its boundaries
3. Language used in BC does NOT suffer from Linguistic Challenges

MODELS CAN EVOLVE INDEPENDENTLY !!!

Each Bounded Context has its own Ubiquitous Language; that is meaningful only within that bounded context

DDD suggests breaking the problem space into Bounded Contexts
1. Models developed independently within each BC
2. Model applicable within the BC
3. Each BC has a Ubiquitous Language

![image](https://github.com/user-attachments/assets/360784c2-697f-41e0-b679-bd9dad0972ae)

**# Do NOT get hung up on finding the perfect boundaries for the bounded contexts in your domain OK to start with some boundary than None** 

### Bounded Contexts are independent but NOT isolated from other BCs around them; models in BCs collaborate to fulfil requirements of a system

![image](https://github.com/user-attachments/assets/8b637384-b146-4cf3-8ac0-8eb76f2a6422)

![image](https://github.com/user-attachments/assets/61998822-69f1-485f-acc6-9f2a2de376ad)

![image](https://github.com/user-attachments/assets/b466bcf8-deed-487a-b341-e50ddcfd48fe)

![image](https://github.com/user-attachments/assets/fb7cf91b-ae6d-4b13-abbc-aa30e1267ec7)

![image](https://github.com/user-attachments/assets/840c8764-810d-47f8-86bd-3d8f35afe562)

![image](https://github.com/user-attachments/assets/7f14c7dc-8f7b-4e82-a02f-064a89e6ee0f)

![image](https://github.com/user-attachments/assets/d70bff5c-d8b3-4ebb-b382-04862ade6744)

![image](https://github.com/user-attachments/assets/9ec9e98b-8b2b-494b-a5b4-7926faeb3d23)

## Manage the BC Relationships  

Microservices teams use DDD patterns 
• Remember "Big Ball of Mud" is an anti-pattern 
• Document the relationships using Context Maps


![image](https://github.com/user-attachments/assets/96cec832-7256-49b1-9ff1-b415ce9124eb)

* **ACL => Anti Corruption Layer **
* **CF => Conformist Pattern **
* **OHS => Open Host Service **
* **PL =>  Published Language** 

**# * **Benefits of Context Mapping****
* **• Helps in understanding the inter dependencies**
* **• Gauge the Level of Collaboration needed between teams**
* **• Easy to understand the big picture**
* **• Helps with refinement of the BCs | models**


> Quick Review
> • Avoid creating Big Ball of Mud
> • Use well defined relationship patterns in your models
> • Document the relationships using Context Maps


![image](https://github.com/user-attachments/assets/0c4b11f1-89a2-4963-9b5c-aced5b96afc8)

![image](https://github.com/user-attachments/assets/b87f3618-6648-4f66-a288-d7f898980699)

![image](https://github.com/user-attachments/assets/4fc0a6c8-1fd7-434c-84d3-a660bc2b111f)

![image](https://github.com/user-attachments/assets/9eaa74c7-4728-4f27-97b0-ab7c64eb1e15)
![image](https://github.com/user-attachments/assets/1e5cd525-1228-412c-81b4-4b3861d43355)
![image](https://github.com/user-attachments/assets/197e890b-ee16-449c-9c59-35b0e4cace6c)
![image](https://github.com/user-attachments/assets/a9c676d7-f317-44ed-a799-e708aa75adae)

* Separate Ways Teams can work on BC independently 
* Partnership Teams MUST coordinate to make changes
* Shared Kernel Coordination needed ONLY for making changes to the shared components


![image](https://github.com/user-attachments/assets/8c72a314-9c01-4d95-914f-e5b1cb7d062b)

![image](https://github.com/user-attachments/assets/db710e62-3875-4fa6-a2f1-2625c0409794)

![image](https://github.com/user-attachments/assets/36c2c483-1bd0-43ea-a273-30fc07c96226)

![image](https://github.com/user-attachments/assets/4b214a03-9b8a-4a98-b128-4d16f1be881a)

![image](https://github.com/user-attachments/assets/af3f0758-8eb4-47de-887f-17d3a81aef9a)


![image](https://github.com/user-attachments/assets/c6e10578-dabe-4c40-b2d9-2147ed8ef9d8)


![image](https://github.com/user-attachments/assets/1b0b7814-0a42-4eca-be0f-5043dbfca70a)


Quick Review
* Customer-Supplier Upstream BC adjusts to the needs of Downstream BC
* Conformist Downstream conforms to the Upstream Models  - Upstream has no knowledge of Downstream
* ACL Protects the Downstream from Upstream i.e., model translation isolated to the ACL layer
* Asymmetric Relation Downstream BC depends on the Upstream BC

![image](https://github.com/user-attachments/assets/648f455a-c842-4c23-935b-49c862a86c34)

![image](https://github.com/user-attachments/assets/11be105c-64e8-4027-a254-b86af13cdd67)

**OHS -> Open Host Service **

![image](https://github.com/user-attachments/assets/bd41a25f-5865-4bfe-a62f-94863fce88d8)


![image](https://github.com/user-attachments/assets/1ad9d529-8e50-4f88-8d1d-5f2920f75227)

![image](https://github.com/user-attachments/assets/1dca4db2-8778-499b-98ac-f91bd16870b2)

![image](https://github.com/user-attachments/assets/5af78f21-1d88-4855-810f-0173b688848f)

### **Open Host Service (OHS)**
### **Published Language (PL)**
### **Upstream BC exposes common services**
### **Common Language created managed by the team for OHS**

![image](https://github.com/user-attachments/assets/1a916bd0-f6a6-4d3a-bfde-af21593ef75b)










