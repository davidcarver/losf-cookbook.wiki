> "Does the world really need one more configuration management system? What does LosF do better than CFEngine, BCFG2, Puppet, SaltStack, Ansible, and Chef?" - Myself in the past

> "It does less, that's the magic." - Myself in the future

You will not be having a complex dependency tree of actions and objects working in concert like the action of a meticulous mechanical watch using LosF. Philosophically, you don't so much program LosF and let it work. Instead, LosF mimics the way you would work.

Remember that last complex puppet module you made? Remember how much trial and error was required to first accomplish your original goal, then translate that goal into puppet, then test the logic inside puppet? In LosF, your workflow of initially getting it to work is pretty much exactly what the LosF logic will store for you.

LosF is more like a sledge hammer. If you want to install some software, that software will be forced to be installed -no repos, no dependencies, no complaining. 

LosF is not the most flexible, it is the most focused. LosF is not one size fits all, it is one size fits one.


