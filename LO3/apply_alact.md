#### Application: The ALACT Model in a Sixth-Semester Enterprise Engineering Course at Fontys ICT

I can apply the ALACT model to teaching a sixth-semester Enterprise Engineering course at Fontys University of Applied Sciences. At this stage of their education, students are expected to move beyond developing individual software applications and start understanding how larger, distributed enterprise systems are designed, deployed, and maintained.

The course focuses on topics such as distributed systems, messaging, containerisation, Kubernetes, and scalability. These subjects require students to combine theoretical knowledge with practical engineering skills. They must understand not only how individual technologies work but also how they interact within a larger software architecture.

##### 1. Action

The first phase involves delivering educational activities related to enterprise engineering. For example, I might organise a workshop in which students develop a distributed application consisting of multiple services that communicate through a messaging system.

Students could use a message broker to exchange messages between services, Docker to containerise their applications, and Kubernetes to deploy and manage the containers.

The assignment could involve developing a simple order-processing system consisting of several independent services, such as an order service, payment service, and inventory service.

During the workshop, I would introduce the underlying architectural principles, demonstrate the relevant technologies, and guide students through the implementation. Students would then extend the example independently or in groups.

##### 2. Looking Back

After the teaching activity, I would reflect on how students responded to the material and whether they achieved the intended learning objectives.

For example, I might observe that students successfully implemented individual services but struggled to understand how messaging enables communication between independently deployed components.

Similarly, students might be able to deploy containers using Kubernetes but have difficulty understanding how orchestration, horizontal scaling, and load balancing contribute to the scalability and resilience of an enterprise application.

I would consider questions such as:

- Did students understand the purpose of messaging in distributed architectures?
- Could they explain the differences between synchronous and asynchronous communication?
- Were students able to deploy their applications using Kubernetes?
- Did they understand how Kubernetes manages replicas and distributes workloads?
- Could they identify potential scalability bottlenecks?
- Did the practical exercises adequately support the theoretical explanations?

I would also consider feedback from students and colleagues to obtain additional perspectives on the effectiveness of the teaching activities.

##### 3. Awareness of Essential Aspects

The third phase involves analysing the experience to understand why students encountered particular difficulties.

Enterprise Engineering introduces several interconnected concepts that can be challenging to understand independently, let alone as part of a complete architecture.

For example, students might understand how to configure a Kubernetes deployment without understanding why multiple replicas are useful or how they contribute to application availability and scalability.

Similarly, students might successfully implement message-based communication without understanding the implications of asynchronous processing, message delivery guarantees, or eventual consistency.

I would consider whether the complexity of the technologies, the level of abstraction, or the structure of the assignments contributed to these difficulties.

Another important consideration is students' prior knowledge. Although sixth-semester students have experience with software development, they may have limited experience with distributed architectures, infrastructure automation, and cloud-native technologies.

I would therefore question whether I introduced too many unfamiliar concepts simultaneously or whether students had sufficient opportunities to understand the underlying architectural principles before working with the technologies.

##### 4. Creating Alternative Methods of Action

Based on these observations, I would consider alternative approaches to improve the learning experience.

One possibility would be to introduce the concepts through a progressively developed enterprise application rather than presenting messaging, containerisation, and Kubernetes as separate topics.

For example, students could follow these steps:

1. **Distributed architecture:** Start by decomposing an application into independent services and explaining the responsibilities of each component.

2. **Messaging:** Introduce asynchronous communication between services using a message broker. Demonstrate how messaging reduces direct dependencies between components.

3. **Containerisation:** Introduce Docker and demonstrate how individual services can be packaged and executed independently.

4. **Kubernetes:** Explain how Kubernetes manages containerised applications, including deployments, services, replicas, and automatic recovery.

5. **Scalability:** Introduce load testing and demonstrate how increasing the number of application replicas can improve the system's ability to handle additional requests.

6. **Evaluation:** Ask students to analyse the architecture, identify potential bottlenecks, and evaluate alternative solutions.

I would also consider using architectural diagrams, demonstrations, and smaller practical exercises to make the relationships between the different technologies more explicit.

Another improvement would be to introduce realistic failure scenarios. For example, students could investigate what happens when a service becomes unavailable, when a message cannot be processed, or when the application receives more requests than it can handle.

These exercises would help students understand that enterprise engineering involves more than making software work under normal conditions. It also requires designing systems that remain reliable, maintainable, and scalable under changing circumstances.

##### 5. Trial

In the fifth phase, I would implement the selected improvements in a subsequent workshop or course iteration.

For example, I could introduce a progressively developed order-processing application in which students first implement the individual services and subsequently integrate messaging, containerisation, and Kubernetes.

I would observe whether this approach helps students understand the relationships between the different architectural components.

I could also introduce a load-testing exercise in which students measure application performance before and after increasing the number of Kubernetes replicas. Students would analyse the results and explain whether horizontal scaling improved the system's performance.

To evaluate the effectiveness of the changes, I would consider:

- Can students explain the role of messaging in distributed systems?
- Can they independently deploy and manage applications using Kubernetes?
- Do they understand the relationship between replicas, load balancing, and scalability?
- Can they identify architectural bottlenecks and propose improvements?
- Are students better able to integrate the different technologies into a coherent enterprise architecture?

The results would provide input for another cycle of reflection and improvement.

##### Reflection on my teaching approach

I consider the ALACT model particularly useful for teaching Enterprise Engineering because the subject involves complex technologies and architectural concepts that are continuously evolving.

My academic and professional background in Computer Science, software engineering, and model-driven engineering provides a strong technical foundation for teaching these subjects. However, technical expertise alone does not guarantee that students will understand complex architectural concepts or be able to apply them independently.

In a sixth-semester course, I believe it is particularly important to connect theoretical principles with realistic engineering challenges. Students should understand why particular architectural decisions are made and what their consequences are for maintainability, reliability, and scalability.

For example, rather than simply teaching students how to configure Kubernetes, I would encourage them to investigate why container orchestration is useful, how horizontal scaling works, and which limitations remain even when additional replicas are deployed.

I would also encourage students to experiment with different architectural solutions and evaluate their trade-offs. This could involve comparing synchronous and asynchronous communication, investigating different messaging strategies, or measuring application performance under different workloads.

An important aspect of my professional development is recognising that technologies and best practices in enterprise engineering evolve continuously. Messaging platforms, container orchestration, and cloud-native architectures provide opportunities to keep expanding my technical knowledge while also reflecting on how these subjects can best be taught.

Ultimately, applying the ALACT model helps me systematically evaluate my teaching practice, identify areas for improvement, and experiment with alternative instructional approaches. By combining technical demonstrations, practical assignments, architectural discussions, and reflection, I aim to help students develop the knowledge and engineering skills required to design and evaluate scalable enterprise systems.
