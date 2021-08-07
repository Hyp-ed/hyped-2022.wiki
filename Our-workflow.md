In past years, we tended to work in a very ad-hoc manner with little structure, and consequently the completion dates of tasks and projects by were difficult to foresee. To combat this, this year we'd like to introduce a workflow that gives the team a bit more organization, and make it easy to plan and monitor our progress through the year. We take inspiration from Agile workflows and try to adapt it to best suit the HYPED software team, described here.

The whole point of this workflow is so that we are more responsive and capable of adapting to changing requirements. If the actuation system for the brakes suddenly change, we want to be able to accommodate this change as quickly as possible. This means we build our system incrementally in small steps, and are constantly prioritizing and redefining our work to be done. Whenever we build our system incrementally, we release a MVP version of the software as defined by our predetermined release cadence.

## How work is structured and defined

One issue we've faced in the past, is making sure the tasks that compose our projects get defined clearly enough, and making sure we're speaking on the right abstraction level when talking with members from the other technical teams. Basically, oftentimes we'd give ourselves big and ambiguous projects, where the proper direction and steps to follow were not quite clear. Also, we would like to avoid talking about overly technical software details when talking with other technical teams and even other software members, as frequently this level of detail isn't quite required and a higher level of abstraction is warranted.

To mitigate the issues described above, we've decided to adopt a three tiered structure to how we define our work:

1. **Projects** (abstraction level of other tech heads/members)
2. **Tasks** (abstraction level of other members within all of software)
3. **Subtasks** (abstraction level of other members within respective software subteam)

**Projects** are broad high level goals, that ultimately are what is required for the pod to be functional. An example project is *GUI for competition day*. Ultimately, the standard by which a project is defined by, is if it can be understood easily by the tech heads and members of other technical teams. If it is too technically involved and they would maybe have a bit of trouble following along, then it is most likely too specific to be a project. Projects are composed of tasks, the next level down.

**Tasks** are the next level down, and are defined as being on the abstraction level of other members within all of software. What this means is that everyone who is on the software team should not have difficulty with understanding the nature of the task, but members from other tech teams might not be quite sure. An example task, part of the example *GUI for competition day* above, would be *Research high level technical stack for GUI*. Other tech team members might not be quite sure what a "technical stack" is, but members on software should know roughly what is meant by "technical stack", the scope of this task, and what it should accomplish. Tasks are composed of subtasks, the next level down. As a very general rule of thumb, tasks should roughly be the scope of 1 or 2 weeks (very very rough rule, feel free to ).

**Subtasks** are the smallest unit of work, and are defined as being on the abstraction level of other members within the respective software subteam. Subtasks are very specific and clearly defined, and likely only make full sense to people on your respective subteam. For example, "research data marshalling options between pod and backend" might not be so clear to other software subteams, but should make perfect sense to everyone on the telemetry subteam. As a very general rule of thumb, subtasks should roughly be the scope of a few days.

All three levels are constantly subject to change, as over the year we will inevitably face changing requirements. Nothing is ever set in stone, and everything is extremely fluid and free to be moved around.

## Who does what

Like how work is structured, the software team is structured using three tiers.

1. **Tech heads**
2. **Project managers**
3. **Development team**

**Tech heads** are responsible for the overall software team direction and making sure the high level goals of the software team align with the other tech teams. Using our levels of work, this translates into defining the projects and also assisting project managers with defining tasks. Basically, tech heads are responsible for the "what" but not necessarily the "how".

**Project managers** are responsible for tackling a few of these high level goals set out by the tech heads, and determining how these should be accomplished. This translates into project managers being totally responsible for 1 or more projects, and making sure these projects are progressing appropriately, and that the development members working on them are supported and know how to accomplish the project. They assist the tech heads with defining projects, but are primarily concerned with defining tasks and their relevant subtasks for the projects they are responsible for. In short, project managers, are responsible for the "hows" of the "whats".

The **development team** is responsible for the actual implementation. This translates into implementing the subtasks in order to complete tasks, and eventually complete a project. They also help define tasks together with project managers.

There will of course be a lot of overlap between everyone's responsibilities, and what's explained above are loose guidelines instead of strict rules. Development team members will undoubtedly be involved with defining tasks and also projects, project managers will be working a lot on implementation, and tech heads will be dipping in wherever help is needed.