Docker vs Kubernetes
Lesson
A question almost everyone asks at this point: if I have Kubernetes, do I still need Docker? Is one replacing the other?

No. They do different jobs, and they work together.

Docker builds and runs a single container on a single machine. You give it an image and it starts a container from that image. That is its job, and Kubernetes does not replace it.

Kubernetes orchestrates many containers across many machines. It does not build images and it does not, by itself, run a container on a bare machine. Instead it decides which machine each container should run on, tells that machine to start it, watches it, and replaces it if it fails. To actually start the container on a machine, Kubernetes uses a container runtime - the same kind of low-level engine Docker is built on.

So the relationship is not "one or the other." You build your image with Docker, and Kubernetes runs many copies of that image across a fleet of machines for you.

× Docker
Builds an image
Runs one container on one machine
You start and stop it by hand
No idea about "10 copies"
No idea about other machines
× Kubernetes
Does not build images
Runs many containers on many machines
You declare what you want, it maintains it
Keeps exactly the number of copies you asked for
Spreads containers across all machines
Cluster and nodes
That "fleet of machines" has two names worth learning now, because they come up constantly.

A node is a single machine Kubernetes can run containers on. It might be a physical server or a virtual machine in the cloud. To Kubernetes, a node is just "a machine with room to run containers."
A cluster is the whole group of nodes working together under Kubernetes, treated as one big pool of computing power. Instead of thinking "server A, server B, server C," you think "my cluster," and Kubernetes places containers onto whichever node has room.
Cluster: all nodes together, as one pool

Node - machine 2

container

Node - machine 1

container

container

Add a node and the cluster gets bigger. Remove one and Kubernetes shifts its work to the others. This is how a single container's death stops being a crisis: there is a whole cluster ready to keep your app running.

What Kubernetes gives you that Docker alone cannot
Once Kubernetes is managing your containers, two big abilities come with it, and both directly answer the problems with Docker alone:

Auto-healing. If a container crashes, Kubernetes notices and starts a fresh one automatically. No human has to wake up at 3am. The system repairs itself.
Auto-scaling. Kubernetes can add more copies of your app when traffic rises and remove them when it falls, on its own. The "I suddenly need ten copies" scramble becomes something the cluster handles for you.
Docker gives you the container. Kubernetes keeps a whole fleet of them alive, spread out, and the right size for the moment. That is the split, and it is why teams use both.
-------------
What is orchestration
Lesson
Kubernetes is often called a "container orchestrator." That word, orchestration, is worth unpacking, because it captures what Kubernetes actually does.

Think of an orchestra. There are dozens of musicians, each able to play their own instrument well. But if they all just played whenever they liked, the result would be noise. The conductor does not play any instrument. The conductor's whole job is coordination: keeping everyone in time, bringing sections in and out, and making dozens of separate players work as one piece of music.

Container orchestration is the same idea, with containers instead of musicians. Each container runs its own small piece of the application. On their own they are just separate processes. Something has to coordinate them: start them in the right place, keep the right number running, connect them so they can talk to each other, and replace any that fail. That coordinating role is orchestration, and Kubernetes is the conductor.

Here is how the pieces line up:


  Orchestra                 Kubernetes
  ---------                 ----------
  conductor                 Kubernetes itself
  musicians                 your containers
  "play this piece"         "keep 5 copies of this app running"
  keeping everyone in time  keeping the right containers running everywhere
So when you read that Kubernetes "orchestrates" containers, it means Kubernetes is the coordinator that turns a pile of individual containers into one reliable, running system. It handles placement, health, scaling, and networking so you do not have to conduct each container by hand.

================

Kubernetes architecture
Lesson
A Kubernetes cluster has a handful of parts working together. You will not touch most of them by hand, but knowing what each one does makes everything later much easier to follow. This lesson goes slowly and assumes you have never seen any of these words before.

First, one new word: pod
Kubernetes does not run your container directly. It wraps it in something called a pod and runs the pod. For now, read "pod" as "your container, with a thin Kubernetes wrapper around it." A pod is the smallest thing Kubernetes runs, and it runs on a node (a machine in the cluster). That is all you need for this lesson; pods get a whole topic of their own later.

Two kinds of machines
The machines in a cluster do not all play the same role. They split into two groups.

Worker nodes are the machines that actually run your pods. When your app is running somewhere, it is running on a worker node. Think of them as the hands of the cluster: they do the actual work.
The control plane is the brain of the cluster. It does not usually run your app. Its job is to make decisions and keep watch: where should this pod run, are the right number of copies alive, did something die and need replacing. The control plane holds "what you asked for" and constantly works to make the cluster match it.
You talk to the control plane and say what you want. It arranges for the worker nodes to make it real. Each side is made of a few named parts, so let us open them up.

Inside the control plane
These four parts run on the control plane and, between them, make all the decisions.

API server - the way in. Every request to the cluster goes through it: your commands, and every other part reporting in. If something wants to read or change the cluster, it talks to the API server. Nothing bypasses it.
etcd - the cluster's memory. It is a database that stores the entire state of the cluster: what you asked for, and what currently exists. When you hear "the cluster remembers," this is where it remembers.
Scheduler - the placer. When a new pod needs to run, the scheduler looks at the worker nodes and picks one that has enough room, then assigns the pod there. It decides where a pod runs.
Controller manager - the fixer. It watches the cluster and keeps reality matching your wish. You asked for three copies but only two are running? The controller manager notices the gap and gets a third started.
Inside a worker node
These three parts run on every worker node and, between them, actually run your pods.

kubelet - the node's agent. It takes the pods assigned to its node, makes sure their containers are actually running, and reports their health back to the control plane.
container runtime - the engine that starts and stops containers on the node. It is the same kind of low-level engine Docker uses. The kubelet tells it what to run.
kube-proxy - the node's networking. It sets up the rules that let traffic reach the pods on that node.
The whole picture
decisions go down,
health comes back up

Worker node 2

kubelet

kube-proxy

container runtime

pod = your container

Worker node 1

kubelet

kube-proxy

container runtime

pod = your container

Control plane

API server
the only way in

scheduler
picks a worker node

etcd
the memory

controller manager
fixes gaps

You do not need to memorize this yet. Two things are worth holding onto: every request reaches the API server first, and the kubelet on some worker node is what ends up running your container. The next lesson walks one pod through all of these parts, step by step, so you can see how they cooperate.

----------------

How a pod gets deployed
Lesson
You have met the parts of a cluster. Now watch them work together. This is the single most useful thing to understand early: what actually happens, step by step, between you asking for a pod and that pod running. Follow it once slowly and the whole system stops feeling like magic.

Say you ask Kubernetes to run one pod. Here is the journey.

Step 1: your request reaches the API server
You run a command asking for a pod. It travels to the API server, the one door into the cluster. The API server checks the request makes sense (is it valid, are you allowed) and accepts it.

Step 2: the desired state is saved in etcd
The API server writes your request into etcd, the cluster's memory. At this moment your pod "exists" only as a note in etcd that says "this pod should run." Nothing is actually running yet. Kubernetes now knows what you want.

Step 3: the scheduler picks a node
The scheduler is always watching the API server for pods that have no node yet. It notices your new pod, looks at the worker nodes, and picks one with enough room. It tells the API server "put this pod on worker node 2," and the API server records that choice in etcd. The pod now has a home, but still nothing is running.

Step 4: the kubelet on that node notices
Every kubelet watches the API server for pods assigned to its own node. The kubelet on worker node 2 sees "a pod has been assigned to me" and takes responsibility for it.

Step 5: the container is started
The kubelet tells its node's container runtime to pull the image and start the container. The container runtime does exactly that. Your app is now actually running. kube-proxy on the node sets up the networking so the pod can be reached.

Step 6: the status flows back
The kubelet reports "this pod is running and healthy" back to the API server, which saves that in etcd. Now when you ask the cluster how your pod is doing, it can answer, because the real state was written back to memory.

1 run this pod

2 save desired state

3 scheduler picks a node

writes the choice back

4 a pod is assigned to me

5 pull image, start container

6 report status back

You

API server
the one door in

etcd - the memory

scheduler

kubelet on that node

container runtime
+ kube-proxy networking

Notice the pattern: nothing talks to anything else directly. The scheduler, the kubelet, and the controllers all work by watching the API server and writing back to it, with etcd holding the record. Each part does one small job and reacts to what it sees. That loop - compare what you want to what exists, then close the gap - is the heartbeat of Kubernetes, and it is exactly why the system can heal and scale on its own.

One addition for later: when you ask for several copies of an app rather than one bare pod, the controller manager is what creates those pod records in the first place, and each one then flows through the same steps above. You will see this in action when you reach Deployments.

---------------

What Kubernetes does for you
Lesson
Earlier you saw four situations Docker alone cannot handle. Kubernetes handles all four. Here is each pain and the Kubernetes ability that answers it, so you know what you are working toward in this skill.

Self-healing
The pain: a container crashes at 3am and stays down until a human restarts it.

Kubernetes constantly checks that the containers you asked for are actually running. If one stops, it starts a fresh replacement on its own, no human needed. This is called self-healing, and it is on by default once your app is managed by Kubernetes.

Scaling
The pain: traffic jumps tenfold and you need ten copies fast, then back to one when it calms down.

With Kubernetes you change a single number, from one copy to ten, and it starts the extra copies for you. It can even watch the load and adjust the number automatically, up during a rush and down afterward.

Rolling updates
The pain: shipping a new version means a gap where nothing is serving and users see errors.

Kubernetes replaces the old version with the new one gradually, a few pods at a time, keeping the old ones serving until the new ones are ready. Users keep getting responses throughout. And if the new version is broken, you can roll back to the previous one.

Service discovery
The pain: pods come and go, and their addresses change, so how does one part of your app reliably find another?

Kubernetes gives a group of pods a single stable name and address that does not change even as the pods behind it are replaced. Other parts of your app talk to that steady name instead of chasing individual pods.


  pain (Docker alone)           Kubernetes ability
  -------------------           ------------------
  crash stays down          ->  self-healing
  need 10 copies now        ->  scaling
  update causes downtime    ->  rolling updates
  pod addresses keep moving ->  service discovery
Every one of these gets its own topic later, with hands-on practice. For now, this is the payoff: the things that were your problem with Docker alone become the cluster's job with Kubernetes.

-------------

What is kubectl
Lesson
A cluster does not do anything until you tell it what you want. The tool you use to talk to a Kubernetes cluster is kubectl (many people say "cube control" or "cube cuttle"). Almost everything you do with Kubernetes goes through kubectl commands.

When you run a kubectl command, it does not talk to the containers directly. It sends your request to the cluster's API server - the front desk you met in the architecture lesson. The API server carries out the request and sends an answer back, which kubectl prints for you.

type a command

sends request

carries it out

answer travels back

you

kubectl

API server
the front desk

the cluster

Every kubectl command follows a simple shape:


kubectl <verb> <resource>
The verb is what you want to do (get, describe, create, delete). The resource is what you want to do it to (nodes, pods, and many more you will meet). For example, "get nodes" means "show me the nodes," and "get pods" means "show me the pods."

You do not need to memorize any commands yet. The idea to hold onto is that kubectl is your one way in: you type a command, it reaches the API server, and the cluster responds. Next you will create a cluster for kubectl to talk to.

kubectl get nodes- > lists all nodes

kind create/delete cluster -> creates/deletes cluster, here kind is used for testing depends on type of application

kubectl describe node node-name -> list all details about the node

kubectl get node kind-control-plane -o json -> detailed way in json

kubectl get node kind-control-plane -o yaml -> detailed way in yaml


kubectl explain pod-> helps in yaml formatting for pod like help command

kubectl explain pod.spec -> same way of helping but inside pod.spec

To run a command against a specific namespace, add -n and its name:

kubectl get pods -n kube-system  -> list pods from that namespace

kubectl get pods -A  -> to list all pods across all namespscaes
------------

Why a pod and not just a container
It is a fair question. You already had containers in Docker, so why does Kubernetes add a layer on top?

The reason is that Kubernetes needs a single, consistent unit it can schedule onto a node, give a network address, restart, and report status for. Wrapping the container in a pod gives it that unit. It also leaves room for the rare cases where two tightly linked containers need to share the same address and storage and run side by side. You will not need that for a long time, but it is why the pod exists as its own thing.

So the mental swap from Docker is small but important. Where you used to think "run a container," in Kubernetes you think "run a pod," and the pod carries your container. In the next lesson you will create one.

-> kubectl run web --image=nginx:alpine -> creates the pod nginx with name web

-> kubectl describe pod web -> give all details of the pod

Commands introduced
kubectl logs <pod> - print what the container in the pod has written to its output
kubectl logs -f <pod> - follow the log live as new lines appear

Running a command inside a pod
Lesson
Sometimes reading logs is not enough - you want to get inside the running container and look around. Maybe you want to check a file it wrote, see its environment variables, or test a command from where the app actually runs. In Docker you did this with docker exec. In Kubernetes the command is kubectl exec, and it works the same way.

A one-off command
To run a single command inside a pod and get its output back:



kubectl exec web -- hostname
Everything after the -- is the command to run inside the container. The -- matters: it tells kubectl "stop reading options for yourself here, the rest belongs to the command inside the pod." This example runs hostname inside the web pod and prints the result - which, handily, is the pod's own name, since a pod's hostname is its name.

You can run any command the container has. For instance, to list the web root of the nginx pod:



kubectl exec web -- ls /usr/share/nginx/html
An interactive shell
To get a shell inside the pod and poke around by hand, add -it and run a shell:



kubectl exec -it web -- sh
This drops you into a prompt inside the container, just like docker exec -it <container> sh did. From there you type commands normally, and you leave with exit. The -i keeps the connection open for your input and -t gives you a proper terminal - the same two flags you used with Docker.

The mapping is direct:



docker exec <container> <cmd>   ->   kubectl exec <pod> -- <cmd>
Use the one-off form when you know exactly what you want to check, and the interactive shell when you want to explore. Next you will exec a command into a pod and prove it ran.

Commands introduced
kubectl exec <pod> -- <command> - run a single command inside the pod and print its output
kubectl exec -it <pod> -- sh - open an interactive shell inside the pod

kubectl exec web -- sh -c 'echo "it works" > /tmp/ran.txt'

kubectl delete pod web

kubectl apply -f web.yaml -> to apply pod yaml

Applying a manifest
Lesson
You have a file that describes a Pod, but nothing is running yet. The file is just a wish. The command that hands your wish to Kubernetes and makes it real is kubectl apply.

You point it at your file with -f, which stands for "file":



kubectl apply -f web.yaml
When you run this, kubectl reads the file, sends the description to the cluster, and Kubernetes goes to work making reality match it. Because the file said "a Pod named web running nginx:alpine," you end up with exactly that Pod running - the same result as kubectl run, but now driven by a file you can keep.

The word apply is chosen carefully, and it captures the declarative idea from the first lesson. You are not saying "create this" or "change that." You are saying "make the cluster match this file," and Kubernetes works out which of those it needs to do:

If the Pod named web does not exist yet, apply creates it.
If a Pod named web already exists, apply updates it to match the file, changing only what differs and leaving the rest alone.
If the Pod already matches the file exactly, apply does nothing at all.
This is why apply is the command you reach for again and again. You do not have to remember whether something exists yet or track what state it is in. You describe what you want and apply it, and the same command does the right thing every time. Run it once and it creates; run it again after editing the file and it updates. You will lean on that update behaviour in a couple of lessons.

Kubernetes matches your file to an existing object by its kind and its name. Your file says kind Pod, name web, so apply looks for a Pod called web. That is why the name in metadata matters so much - it is the handle Kubernetes uses to decide between creating a new object and updating one it already has.

After you apply, you check the result with the commands you already know. kubectl get pods shows whether the Pod exists and whether it is Running, and kubectl describe pod web shows the detail. Applying a file and then looking at the live object is the everyday loop of working with Kubernetes.

Commands introduced
kubectl apply -f <file> - create or update the objects described in a manifest file so the cluster matches it

kubectl apply  -f web.yaml   ->  make the cluster match this file
kubectl delete -f web.yaml   ->  remove what this file describes

--------------------

Writing a ReplicaSet manifest
Lesson
You know the three fields a ReplicaSet needs. Now put them into a real manifest so writing one does not feel like guesswork. You already write pod manifests, and a ReplicaSet manifest is that same skill with a wrapper around it.

Start with the header. You want a ReplicaSet, so kind is ReplicaSet. Here is the first difference from a pod: a plain Pod lived under apiVersion: v1, but ReplicaSets live under apiVersion: apps/v1. The apps group is where the workload controllers live, and you will use that same apps/v1 for Deployments later. Then give it a name under metadata the same way you always have.

Under spec you write the three fields from the last lesson:


apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: nginx:alpine
Read it top to bottom and it says exactly what you want: keep three (replicas: 3) pods that match app: web (selector), and stamp each one out from this recipe (template) which runs nginx:alpine and is labelled app: web.

Two things are worth pointing at directly, because they are where people slip.

selector.matchLabels is written the same way you wrote selectors in the previous topic - a label key and value the ReplicaSet looks for. Here it looks for app: web.
The labels inside template.metadata.labels must match that selector. Notice app: web appears twice on purpose - once as the thing the ReplicaSet selects on, and once as the label stamped onto every pod it creates. They line up, so the pods the ReplicaSet makes are pods it recognises as its own. If those two disagreed, the ReplicaSet would keep making pods it does not count and never settle. Keep them identical.
Just like a pod manifest, writing this file changes nothing yet - it is a description sitting on disk. Nothing runs until you apply it, which is the very next task. There you will write this file and bring three pods to life with a single command.

--------------------------------------

What is a Deployment
Lesson
You now know two ways to keep pods alive. A bare pod is a one-off with nothing watching it. A ReplicaSet fixes that - it holds a desired number of pods and replaces any that vanish. So the self-healing problem is solved. Why is there yet another object to learn?

Here is the gap. A ReplicaSet is very good at one thing - keep N copies of this exact pod running. But real apps change. Tomorrow you will want to move from nginx:alpine to a newer image, and you will want that change rolled out gradually, without taking the whole app down, with a way to undo it if the new version misbehaves. A ReplicaSet has no idea how to do that. It only knows "match this count."

A Deployment is the object that fills that gap, and it is the object you will actually reach for every day. You almost never create a ReplicaSet by hand. You create a Deployment, and the Deployment creates and manages a ReplicaSet for you.

Think of it as one more layer of management, each layer with a clear job:

creates and manages

creates and manages

Deployment
run my app, keep it healthy,
update it safely

ReplicaSet
keep exactly 3 copies
of this pod running

Pods
nginx nginx nginx

Read it top to bottom. You tell the Deployment what you want - which image, how many copies. The Deployment makes a ReplicaSet to hold that count. The ReplicaSet makes the pods and keeps their number correct. Every layer you already learned is still doing its job underneath.

What the Deployment adds
On top of the self-healing you already get from a ReplicaSet, a Deployment adds two things that matter in real work:

Updates - change the image in the Deployment and it rolls the change out pod by pod, so the app keeps serving while it swaps versions.
Rollback - if the new version is bad, it can switch back to the previous one, because it remembers the ReplicaSet that came before.


Creating a Deployment
Lesson
There are two ways to create a Deployment, and you already know both styles from earlier topics - the quick command and the written manifest.

The quick way with kubectl create
For a fast one-liner, there is a command that builds a Deployment for you:



kubectl create deployment web-app --image=nginx:alpine
This is the Deployment cousin of the kubectl run you used to make a single pod. It creates a Deployment named web-app running the nginx:alpine image. By default it asks for one replica, so you get one pod, wrapped in a ReplicaSet, wrapped in the Deployment.

It is handy for a quick test, but just like with pods, the command has limits - it only exposes a few options, and nothing about it is written down for next time. For anything you want to keep, you write a manifest.

The manifest way
A Deployment manifest looks a lot like the Pod manifest you already wrote, with two important differences. First, kind is now Deployment. Second, because a Deployment is not a core object like a Pod, its apiVersion is apps/v1, not the plain v1 you used for pods.



apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
        - name: web
          image: nginx:alpine
Most of this is familiar from the ReplicaSet manifest, because a Deployment carries the same three parts inside its spec:

replicas - how many pods you want. Here, three.
selector.matchLabels - which pods this Deployment owns, by label.
template - the pod blueprint stamped out for each copy, with its own metadata.labels and a spec.containers list holding your image.
The selector labels and the template labels must match - the Deployment finds its pods by the very label it stamps on them. That rule is the same one you met with ReplicaSets.

You apply this file exactly as you applied a Pod manifest, with kubectl apply -f, and you look at Deployments with kubectl get deploy (deploy is just the short name for deployments). In the task after this, you will write and apply one.

Commands introduced
kubectl create deployment <name> --image=<image> - quickly create a Deployment from an image
kubectl get deploy - list Deployments (deploy is short for deployments)

----------

Scaling with kubectl scale
Lesson
Sometimes you need more copies right now. The alert is firing, traffic is climbing, and you want the fastest possible way to say "give me four of these." For that moment there is a single command built for exactly one job - changing the replica count of something that already exists.

That command is kubectl scale. You name the Deployment and the number of replicas you want, and Kubernetes goes and makes it so:


kubectl scale deployment web-scale --replicas=4
Read it left to right and it says just what it does: scale the Deployment named web-scale to four replicas. The moment you press enter, the Deployment's desired count becomes four. If one Pod was running, three new ones start. If six were running, two are removed. Within a few seconds you have four.


Triggering an update
Lesson
A rolling update starts the moment the Deployment's desired image changes. So triggering one comes down to a single question: how do you change the image the Deployment asks for? There are two ways, and they do the same thing.

The first is the declarative way you already know from manifests. You open the Deployment's YAML file, change the container image line from the old tag to the new one, and apply the file again:


kubectl apply -f rollout-web.yaml
Kubernetes compares the file to the live Deployment, sees the image differs, and begins a rolling update to reach the new state. This is the same edit-and-re-apply loop from the manifests topic, only now the object is a Deployment, so the change rolls out gradually instead of replacing a single Pod.

The second is a quick imperative command that changes the image in place without editing a file. It is handy for a fast version bump:


kubectl set image deployment/rollout-web web=nginx:1.27-alpine
Read that right to left. deployment/rollout-web is which Deployment to change. web=nginx:1.27-alpine means "set the container named web to the image nginx:1.27-alpine." The container name on the left of the = must match the container's name in the Deployment, not the Pod name and not the Deployment name. As soon as this command runs, the rollout begins.

Which should you use? For anything you want to keep, prefer editing the manifest and applying it, so the change is written down and reviewable, exactly as the manifests topic argued. kubectl set image is perfect for a quick change or a demo, but the live Deployment now differs from your file until you update the file to match. In this topic you will use set image because it is fast and keeps the focus on the rollout itself.

One thing to know: changing the image to the value it already has does nothing. Kubernetes only rolls out a change when the desired state actually differs from the current state. No difference, no rollout.

Commands introduced

kubectl rollout status deployment/rollout-web --timeout=25s


kubectl set image deployment/NAME CONTAINER=IMAGE - change a Deployment's container image in place, which triggers a rolling update


Rolling back to a previous version
Lesson
Sooner or later you will ship a version that misbehaves. The new image has a bug, or a bad config, and you need the previous, known-good version back - fast, and without hunting through notes for what its image tag was. This is the moment the rollout history pays off.

One command undoes the last rollout:



kubectl rollout undo deployment/rollout-web
This tells the Deployment to go back to the revision just before the current one. Because the history remembers exactly what that revision was - its image and settings - the Deployment simply rolls out that older version again. And here is the nice part: the rollback is itself a rolling update. It brings the old version back gradually, new-Pod-ready before old-Pod-removed, 

Both live under the Deployment's update strategy in its spec, and both are set for you with sensible defaults, so you rarely have to touch them. But knowing what they mean explains the pace of every rollout you will ever watch.

maxUnavailable - how many replicas are allowed to be missing during the update. If you have 3 replicas and maxUnavailable is 1, then at least 2 must stay up and serving at all times. This is your floor: it protects capacity. Set it lower and the rollout is gentler but slower; set it higher and Pods can be taken down faster, at the cost of running with fewer replicas mid-update.

maxSurge - how many extra replicas Kubernetes may create above the desired count during the update. If you have 3 replicas and maxSurge is 1, the Deployment may briefly run 4 Pods while it swaps versions - the extra one is a new-version Pod coming up before an old one leaves. This is your ceiling: it lets new Pods start before old ones go, which keeps full capacity available throughout.



  3 replicas, maxUnavailable 1, maxSurge 1

  never fewer than 2 serving  (3 - maxUnavailable)
  never more than  4 running  (3 + maxSurge)
  the rollout moves within that band, one step at a time
So the two knobs together draw a band. maxUnavailable sets how far the count may dip below target; maxSurge sets how far it may rise above. Kubernetes moves the rollout forward while staying inside that band, which is what makes the swap gradual instead of all-at-once.

----------------

What is a Service
Lesson
The problem was that pod IPs keep changing. The fix is an object that sits in front of your pods and gives them one address that never moves.

A Service is a stable front door for a set of pods. It has its own name and its own IP, and neither ever changes for as long as the Service exists. You talk to the Service, and it forwards your request to one of the pods behind it. When a pod is replaced with a new one at a new IP, the Service quietly starts sending traffic to the new pod. Callers never notice, because they were never talking to a pod directly - they were talking to the Service.

Creating a ClusterIP Service
Lesson
There are two ways to create a Service, and they mirror the two ways you already know for everything else in Kubernetes - a quick command, or a manifest.

The quick way - kubectl expose
If you already have a Deployment running, one command puts a Service in front of it:



kubectl expose deployment shop --port=80
Read that as "expose the Deployment named shop on port 80." Kubernetes creates a Service, also named shop by default, of type ClusterIP. It copies the Deployment's pod labels into the Service's selector for you, so the Service immediately points at that Deployment's pods. The --port=80 says the Service listens on port 80 and forwards to port 80 on the pods. This is the fastest way to give a Deployment a stable front door.

If you want to see the Services you have, ask for them:



kubectl get svc
svc is just the short name for services. Each row shows the Service's name, its type (ClusterIP here), its stable cluster IP, and the port it listens on. That cluster IP is the address that never changes.

The manifest way
For anything you want to keep and version, you write the Service as a manifest, the same four fields you already know:



apiVersion: v1
kind: Service
metadata:
  name: shop
spec:
  selector:
    app: shop            # pick pods carrying the label app=shop
  ports:
    - port: 80           # the Service listens on 80
      targetPort: 80     # and forwards to port 80 on each pod
The important line is selector. It says which pods this Service sends traffic to - any pod with the label app: shop. There is no type field here, and that is fine: when you leave it out, Kubernetes uses ClusterIP, the default. port is the port the Service answers on, and targetPort is the port on the pod it forwards to. For nginx both are 80.

You apply this file with kubectl apply -f, exactly as you applied Pod and Deployment manifests. kubectl expose is handy for a quick front door; the manifest is what you keep in your repo as the source of truth.

Commands introduced
kubectl expose deployment NAME --port=PORT - create a ClusterIP Service in front of a Deployment
kubectl get svc - list the Services in the cluster

Kubernetes keeps the result of that matching in an object you can look at, called the Endpoints of the Service. The Endpoints are simply the list of pod IPs (and ports) that currently match the selector - the real addresses the Service forwards to right now. You read them with:



kubectl get endpoints shop
For a shop Service in front of two ready pods, you see something like:



NAME   ENDPOINTS                       AGE
shop   10.244.0.5:80,10.244.0.6:80     3m
Two pod IPs, each on port 80 - one per running pod. This is the Service's view of "who is behind me at this moment." Scale the Deployment to four pods and this list grows to four entries; delete a pod and its IP drops off as soon as the replacement is not yet ready, then the new IP appears. The Endpoints list tracks reality.

Endpoints are also the single best debugging tool for a Service that "returns nothing." If a Service is not working, look at its Endpoints first. A healthy Service shows one or more pod IPs. An empty Endpoints list means no pod matches the selector - almost always because the selector labels and the pod labels do not agree. A Service with no endpoints has nowhere to send traffic, so it just fails silently. You will meet exactly that situation in this topic's scenario at the end.


Service discovery with DNS
Lesson
A Service has a stable IP, which already solves the changing-address problem. But you still would not want to type an IP like 10.96.0.42 into your app's config - IPs are hard to remember and can differ between clusters. Kubernetes gives you something far nicer: you reach a Service by its name.

Every cluster runs a small built-in DNS server. When you create a Service, Kubernetes automatically registers a DNS name for it. From inside the cluster, any pod can reach the shop Service just by using the name:



http://shop
No IP anywhere. The DNS server turns the name shop into the Service's stable ClusterIP, and the Service forwards on to a live pod. This is called service discovery - apps find each other by name instead of by address. It is the Kubernetes answer to the same job Docker networks did when containers on a user-defined network could reach each other by container name.

The short name shop works when the caller is in the same namespace as the Service. The full, always-correct form of the name is:



shop.default.svc.cluster.local
Read it right to left: cluster.local is the cluster's DNS root, svc says this is a Service, default is the namespace the Service lives in, and shop is the Service name. A pod in a different namespace uses this longer form (or at least shop.default) to be explicit about where the Service lives. Within the same namespace, the short shop is enough because Kubernetes fills in the rest.

You can prove this works without deploying anything permanent. Run a throwaway pod, have it fetch the Service by name, and let it delete itself when it finishes:



kubectl run svctest --rm -i --restart=Never --image=busybox \
  --command -- wget -qO- http://shop
That starts a tiny busybox pod named svctest, runs wget against http://shop from inside the cluster, prints whatever the Service returns, and then --rm removes the pod. If the wiring is right you see the nginx welcome HTML come back - proof that a name resolved to a Service, which forwarded to a pod, which answered. This run-and-remove pattern is the standard way to test in-cluster reachability from a clean, disposable client.

Commands introduced
kubectl run NAME --rm -i --restart=Never --image=busybox --command -- ... - run a throwaway pod for a one-off test, then delete it

ClusterIP is internal only
Lesson
You just reached the shop Service by name from a pod inside the cluster. That word "inside" matters, and it is the one limit of a ClusterIP Service worth understanding before you move on.

A ClusterIP Service is reachable only from within the cluster. Its stable IP is a cluster-internal address, and its DNS name resolves only inside the cluster's own network. Pods can use it, and other Services can use it, but your laptop cannot. If you open a browser on your machine and type the Service's cluster IP or the name shop, nothing answers - the same "the server is running but I cannot connect" feeling you met with unpublished container ports in Docker.

blocked: no path
in from outside

works

your laptop
outside the cluster

ClusterIP Service

test pod
inside the cluster

This is not a flaw. Most Services are meant to be internal. A database, a cache, an internal API - these should be reachable by other pods and nobody else. ClusterIP is exactly right for them, and internal-by-default is a safe default. You had to use a throwaway pod in the last lesson for precisely this reason: only something inside the cluster can talk to a ClusterIP Service.

But some Services do need to face the outside world - a website, a public API, anything a user hits from a browser. For those, ClusterIP alone is not enough, because there is no route in from your laptop. Kubernetes solves that with other Service types and tools that open a door from outside to a Service: NodePort, and kubectl port-forward. Those are the subject of the next topic.

For now, hold two facts: a ClusterIP Service gives your pods one stable name and IP, and that address lives inside the cluster. Reaching it from your own machine is the next problem to solve, and it builds directly on the ClusterIP Service you already have.

Why there are different Service types
Lesson
In the last topic you gave a group of pods one steady address with a Service. From a test pod inside the cluster you reached it by name and it just worked. Then, if you tried the same address from your own machine, a browser or a curl on the host, nothing answered.

That is not a bug. The Service you built was a ClusterIP Service, and a ClusterIP is reachable only from inside the cluster. It is a private, in-cluster address - perfect for one pod talking to another, and useless for anyone standing outside.

But most apps exist to be reached from outside: real users, your laptop, another system. So Kubernetes lets a Service pick how far its door opens. Every Service has a type field. Leave it out and you get ClusterIP. Set it, and you can widen the reach step by step.

There are four types, and this whole topic walks through them:

ClusterIP - internal only, the default. Pod-to-pod traffic.
NodePort - opens a fixed port on every node so outside traffic can get in.
LoadBalancer - asks a cloud provider for a real external address.
ExternalName - the odd one out, points a name at an address that lives outside the cluster.
A quick way to decide which you want is to ask where the traffic comes from:


 Where does the traffic come from?

 inside the cluster only .......... ClusterIP     (default)
 outside, a quick node port ....... NodePort
 outside, a real cloud address .... LoadBalancer
 an address outside the cluster ... ExternalName
One more thing that makes these easier to remember: the wider types build on the narrower ones. A NodePort Service still has a ClusterIP inside it. A LoadBalancer Service still has a NodePort and a ClusterIP inside it. Each type wraps the one before and adds a wider door. Nothing you learned about ClusterIP is thrown away - the other types just stack more on top.

The rest of this topic takes each type in turn, shows what it is for, and points out where a small learning cluster like this one behaves a little differently from a real cloud.

NodePort
Lesson
You have an app running and you want to reach it from outside the cluster, at least for a quick test, without setting up anything in a cloud. That is exactly what a NodePort Service is for.

A NodePort does everything a ClusterIP does - it still gives your pods one steady internal address - and then it does one more thing: it opens the same port number on every node of the cluster. Any traffic that arrives at a node's IP on that port is forwarded inward to your pods.

So the outside address becomes node-ip:nodePort. If you can reach a node, you can reach the app.

node-ip:31000

outside world

NodePort
same on every node

ClusterIP
internal address, still there

pod : 80

Three ports, do not mix them up
A NodePort Service actually names three ports, and it helps to keep them straight:

targetPort - the port your container listens on (80 for nginx).
port - the port the Service itself answers on inside the cluster.
nodePort - the port opened on every node for the outside world.
The nodePort is not a free-for-all. Kubernetes only allows node ports in the range 30000 to 32767. You can pick one in that range, or leave it out and Kubernetes assigns a free one for you. That high range keeps these ports clear of the normal low ports like 80 and 443.

You can create one by exposing a Deployment and asking for the NodePort type:



kubectl expose deployment web-lab --type=NodePort --port=80 --name=web-np
The kind caveat
On this learning cluster the node is a Docker container with no extra port mappings back to the host, so hitting node-ip:nodePort from the host may not connect. That is a quirk of running Kubernetes inside Docker, not a problem with your Service. The NodePort really is opened - you will confirm it is set on the Service - and the next lessons show a reliable way to reach the app locally. On a real cluster with reachable node IPs, plain node-ip:nodePort works.

Commands introduced
kubectl expose with --type=NodePort - create a Service of type NodePort for a Deployment

Reaching an app with kubectl port-forward
Lesson
You just saw that on this cluster a NodePort may not be reachable from the host, and standing up a cloud load balancer only to click around your app locally would be overkill. What you really want during development is a quick, temporary tunnel from your own machine straight to a Service, no matter which type it is.

That tunnel is kubectl port-forward. It opens a port on your local machine and forwards everything that arrives there into the cluster, to a Service or a single pod. While the command runs, connecting to localhost:<port> reaches the app.



kubectl port-forward svc/web-np 8080:80
Read the numbers as local:remote, the same order as Docker's -p. Here local port 8080 forwards to the Service's port 80. With that command running, open another terminal and curl http://localhost:8080 and you land on nginx inside the cluster.

tunnel

your machine
localhost:8080

Service web-np : 80

pod : 80

A few things to hold onto about port-forward:

It runs in the foreground and holds the terminal open until you press Ctrl-C. Close it and the tunnel is gone.
It is for you, on one machine, temporarily. It is not a way to expose an app to real users - nobody else is going through your laptop.
It works against any Service type, and even against a bare pod, which makes it perfect for poking at a debug endpoint or a private admin page.
Because it is interactive and disappears the moment you stop it, an automatic check cannot grade a port-forward in one shot. So in the task that follows you will confirm the app is really serving by reaching your Service from inside the cluster - the very same address a port-forward would tunnel to.

Commands introduced
kubectl port-forward - forward a local port to a Service or pod for temporary local access

LoadBalancer
Lesson
NodePort gets you in from the outside, but a node's IP and a high port like 31000 make an ugly address to hand to real users, and it ties them to one node. For a production app you usually want one clean, stable, public address, with traffic spread across your nodes automatically. That is what a LoadBalancer Service gives you - in a cloud.

When you create a LoadBalancer Service on a cloud cluster (EKS on AWS, GKE on Google, AKS on Azure), Kubernetes asks the cloud provider to spin up a real external load balancer and hand back a public IP. That address shows up in the Service's EXTERNAL-IP column, and users reach your app there on a normal port like 80. Underneath, it is still stacking on what you already know: the load balancer forwards to a NodePort, which forwards to the ClusterIP, which forwards to your pods.

users

cloud load balancer
public IP, port 80

node : nodePort

ClusterIP

pods

The kind caveat
Here is the catch on a learning cluster: kind has no cloud provider behind it, so there is nobody to create that external load balancer. You can still make the Service, and its type really will be LoadBalancer, but its EXTERNAL-IP sits at <pending> forever, waiting for a cloud that is not there.

That pending state is expected on kind, not a failure. So in the task you will create a LoadBalancer Service and confirm its type - and you will not wait for an external IP, because none is coming. On a real cloud cluster the IP usually appears within a minute or two.

One more note for later: in the cloud you rarely want one LoadBalancer per app, since each one costs money and gives you a bare IP. For HTTP traffic you normally put a single Ingress in front of many Services instead, a topic you will meet soon.

Commands introduced
kubectl expose with --type=LoadBalancer - request a cloud load balancer Service (its external IP stays pending on kind)

kubectl expose deployment web-lab --name=web-lb --type=LoadBalancer --port=80  -> will create loadbalancer to service

ExternalName
Lesson
The three types so far were all about letting traffic reach your pods. The last one turns the idea around. Sometimes the thing you need to reach is not in the cluster at all - a managed database, a payment API, some service at an address like db.example.com. Your pods still have to call it, and you would rather call it by a friendly in-cluster name so you can swap the real address later without editing every app.

An ExternalName Service does exactly that. It has no selector, no pods, and no ClusterIP of its own. It is pure DNS: a request inside the cluster for the Service name is answered with the external DNS name you set, so the caller is quietly redirected outward.

You describe it with a small manifest:



apiVersion: v1
kind: Service
metadata:
  name: ext-db
spec:
  type: ExternalName
  externalName: db.example.com
Now any pod that connects to ext-db is sent along to db.example.com. The day the real address changes, you edit externalName in one place and every caller follows - no app change, no redeploy.

A couple of things make ExternalName the odd one out:

It does not proxy or load balance any traffic. It only answers a DNS lookup with another name. The actual connection goes straight from your pod to the external host.
It has no port, no nodePort, and no external IP, because it is not opening any door into the cluster. It points from inside to outside.
Think of it as a nickname the cluster keeps for something that lives elsewhere. The next task creates one from a manifest.

Choosing the right Service type
Lesson
Four types can feel like a lot to weigh up, but the choice almost always comes down to one question: who needs to reach this app, and from where. Here is the whole topic boiled down to a decision you can make in a few seconds.

Only other pods, inside the cluster? Use ClusterIP, the default. This is databases, internal APIs, anything one part of your system calls that the outside world should never touch.
Just need to poke your own app from your machine for a minute? Do not change the type at all - leave it ClusterIP and run kubectl port-forward. It is the fastest, safest way to test locally and it exposes nothing to anyone else.
Need it reachable from outside on a real cluster, quick and simple? Use NodePort, and reach it at a node's IP on the assigned high port.
Want a clean public address in the cloud? Use LoadBalancer. For HTTP apps you usually put a single Ingress in front of several Services rather than one LoadBalancer each, which you will meet soon.
Pointing your pods at something that lives outside the cluster? Use ExternalName to give it a friendly in-cluster name.
As a picture:



 need access from outside the cluster?
   no  -> ClusterIP          (just testing? add kubectl port-forward)
   yes -> running in a cloud?
            no  -> NodePort
            yes -> LoadBalancer   (HTTP? put an Ingress in front)

 pointing at an address outside the cluster instead? -> ExternalName
Two reminders worth keeping. First, ClusterIP is the base that every other type builds on, so nothing you learned about it is wasted - the wider types just wrap it. Second, on a learning cluster like kind, NodePort's reach from the host and LoadBalancer's external IP are both limited, so kubectl port-forward is your reliable friend whenever you want to see an app in your own browser.

-------------------------------

The namespaces every cluster starts with
Lesson
You do not start with an empty building. Every Kubernetes cluster is born with a few namespaces already in place, and it helps to know what each one is for so you can tell your own work apart from the cluster's own plumbing.

List them with:


kubectl get namespaces
namespaces has a short name, ns, so kubectl get ns does the same thing. On a fresh kind cluster you will see four names:

default - the namespace you have been living in this whole time. When a command does not name a namespace, this is the one it uses. Every pod and deployment you have made so far went here.
kube-system - the cluster's own machinery. The API server, the DNS pods (coredns), and the networking bits all run here. You saw this back when kubectl get pods -n kube-system finally showed a busy list. As a rule, you look in here but you do not put your apps here.
kube-public - a small namespace readable by everyone, used for a bit of public cluster info. You will rarely touch it.
kube-node-lease - bookkeeping Kubernetes uses to track that each node is still alive. You never touch it directly.
The two that matter day to day are the first two: default, where your stuff lands unless you say otherwise, and kube-system, where the cluster's own parts live. The other two are just there.

This is also why kubectl get pods on a fresh cluster said "No resources found in default namespace" - it was only ever looking in default, which was empty, while kube-system was full the whole time.

Commands introduced
kubectl get namespaces - list every namespace in the cluste

Creating a namespace
Lesson
Making a namespace is one of the smaller things you will do in Kubernetes, because a namespace holds nothing on its own - it is just an empty labelled area waiting for you to put objects in it. There are two ways to make one, and by now both styles should feel familiar.

The quick way with kubectl create
For a one-off, there is a direct command:



kubectl create namespace dev
That makes a namespace called dev. This is the quick cousin of kubectl create deployment - handy, fast, and nothing about it is written down for next time. You can confirm it exists by listing namespaces again, or by asking for that one namespace by name:



kubectl get namespace dev
The manifest way
Because a namespace is a normal Kubernetes object, you can also describe it in a manifest and apply it, the same way you have applied Pods and Deployments. A namespace manifest is about as short as they come:



apiVersion: v1
kind: Namespace
metadata:
  name: dev
apiVersion is the plain v1, because a Namespace is a core object like a Pod. kind is Namespace. The only thing you have to give it is a name. You apply it with kubectl apply -f exactly as before. The manifest form is the one you keep in a repo so the namespace is created the same way every time.

Either way, the result is the same: a fresh, empty area of the cluster, ready for you to deploy into. That is the next lesson.

Commands introduced
kubectl create namespace <name> - create a namespace directly
kubectl get namespace <name> - show one namespace by name


o send it somewhere else, add -n <namespace> to the command that creates it:



kubectl create deployment web --image=nginx:alpine -n dev
That makes the Deployment web inside dev, not default. The same flag works when you apply a manifest:



kubectl apply -f web.yaml -n dev

-----------------

namespace

kubectl get namespace dev  -> to gtet namespace

kubectl create namespace dev -> to create namespace

Setting your default namespace
Lesson
Once your work lives in dev, typing -n dev on every single command gets old fast. Every get, every apply, every logs, every describe - all with -n dev tacked on. There is a way to change what "default" means for you, so those commands use dev without the flag.

Remember the context from the first cluster topic - the setting that says which cluster kubectl talks to. A context also carries a default namespace, and normally that is default. You can change it to dev:


kubectl config set-context --current --namespace=dev
Read it in plain terms: on the current context, set the default namespace to dev. From now on, a plain kubectl get pods looks in dev, and kubectl create deployment ... creates in dev, no flag needed. It is a preference on your machine, not a change to the cluster - you are just telling kubectl where to point by default.

This does not take anything away. The -n flag still wins whenever you use it, so you can reach into kube-system or default any time with kubectl get pods -n kube-system. And -A still shows every namespace at once. Setting the default just changes the namespace used when you name none.

To see what your default is set to right now, ask kubectl to show the current context, trimmed to just the parts in use:


kubectl config view --minify -o jsonpath='{..namespace}'
That prints the namespace attached to your current context. After the command above it prints dev. To go back to the built-in behaviour later, set it to default the same way.

A word of caution, since it is the flip side of the convenience: after you do this, a bare kubectl get pods no longer means default. If you forget you changed it, an empty or surprising list is usually just you looking in a different namespace than you thought.

Commands introduced
kubectl config set-context --current --namespace=<name> - set the default namespace for your current context
kubectl config view --minify -o jsonpath='{..namespace}' - print the namespace your current context is set to

----------------------------------------
configmaps


The problem with config baked into the image
Lesson
Every real app has settings that are not code. A log level, a colour for the banner, the address of a database, a feature flag that turns something on or off. These values change from one place to another - what you want in a test environment is not what you want in production - even though the program itself is exactly the same.

So a fair question is: where should those settings live?

One tempting answer is to put them right inside the image. Write the log level into a file, bake it into the image when you build it, and ship that. It works, but it has a nasty consequence. The moment you want to change a single value, you have to build a whole new image. Change the banner colour from blue to green? Rebuild. Point at a different database? Rebuild. And because the settings are welded to the image, you cannot use the same image in test and in production - you would need a separate image for each, which defeats the whole point of an image being a portable, reusable artifact.

You already felt this in Docker, and you already saw the fix there. When a container needed a setting, you did not rebuild the image - you passed the value in from the outside when you ran it:


docker run -e APP_COLOR=blue nginx:alpine
The -e flag handed a value to the container at run time. If you had a lot of values, you kept them in a file and pointed at it with --env-file. The key idea was the same either way: the image stays generic, and the configuration is supplied separately when the container starts. The same image could run with blue in one place and green in another, just by changing what you passed in.

Kubernetes runs your containers, so it has the exact same need, and it faces the same choice. You do not want to bake APP_COLOR=blue into the image, and you do not want to scatter the value across every manifest that might use it. You want the configuration to live in one named place, separate from the image, so that the same image can run with different settings depending on where it lands.

That named place is called a ConfigMap, and it is what the next lesson is about. For now, hold on to the problem it solves: settings do not belong inside the image, they belong somewhere outside it that you can change without a rebuild

A ConfigMap is a named bag of configuration data that lives in the cluster, separate from any image. Inside it is a set of key/value pairs - the same kind of KEY=value settings you used to pass with -e in Docker, except now they sit in one object in Kubernetes with a name of their own.

Creating one from the command line
The quickest way to make a ConfigMap is kubectl create configmap. You give it a name and hand it each setting with --from-literal, spelled out as KEY=value:


kubectl create configmap app-settings --from-literal=APP_COLOR=blue
Read that as "create a ConfigMap called app-settings holding one setting, APP_COLOR, whose value is blue." The name app-settings is the handle you will use to look at it or, later, to feed it into a Pod. This mirrors the docker run -e APP_COLOR=blue you saw a moment ago, except the value now lives in a named object in the cluster instead of being attached to one container.

To confirm it landed, you can ask the cluster to list ConfigMaps:


kubectl get configmap
That shows each ConfigMap by name, along with how many keys of data it holds. Seeing your ConfigMap in that list is proof the cluster stored it. In the next lesson you create one yourself.

Commands introduced
kubectl create configmap <name> --from-literal=<KEY>=<value> - create a ConfigMap with the given name holding one key/value setting
kubectl get configmap - list the ConfigMaps in the current namespace


kubectl create configmap app-settings --from-literal=APP_COLOR=blue --from-literal=APP_MODE=production
kubectl get configmap app-settings -o yaml

Building a ConfigMap from literals and files
Lesson
You have made a ConfigMap by typing each setting on the command line with --from-literal. That is perfect when you have a handful of values, and it reads clearly:



kubectl create configmap app-settings \
  --from-literal=APP_COLOR=blue \
  --from-literal=APP_MODE=production
The flag is repeatable, so each --from-literal adds one more key to the ConfigMap. Two flags, two keys. This is the everyday way to set a few named values.

But configuration does not always arrive as tidy KEY=value pairs. Very often it already lives in a file - a .properties file, a .conf file, a small JSON or YAML config, whatever your app expects to read. Retyping that file's contents as a pile of --from-literal flags would be tedious and error prone. For that case there is a second flag, --from-file:



kubectl create configmap app-config --from-file=/root/app.properties
This tells Kubernetes to load a file straight off disk and store it in the ConfigMap. Here is the part to understand clearly, because it surprises people. When you use --from-file, the key becomes the file's name and the value becomes the whole content of that file. So the ConfigMap above ends up with a single key called app.properties, and its value is every line of the file, exactly as written.



  --from-literal=APP_COLOR=blue
      key   = APP_COLOR
      value = blue                     (you typed both parts)

  --from-file=/root/app.properties
      key   = app.properties           (the file's name)
      value = <the entire file>        (its full contents)
That difference is the whole point. --from-literal is for individual named settings you type out. --from-file is for taking a config file you already have and dropping it in whole, under a key named after the file.

Both flags can be repeated, and you can even mix them in one command - a few literals and a file, all in the same ConfigMap. But the two cover different needs, so the one you reach for depends on whether your config is loose values or an existing file.

This bridges the same two habits you had in Docker: -e APP_COLOR=blue passed one value, and --env-file pulled settings out of a file. Here, --from-literal is the one-value habit and --from-file is the whole-file habit. In the next task you build a ConfigMap from a file on disk.

Commands introduced
kubectl create configmap <name> --from-file=<path> - create a ConfigMap from a file, using the file's name as the key and its contents as the value


kubectl describe configmap app-settings -> toshow yaml file but in more good way

kubectl get configmap app-settings -o yaml -> to show the yaml file

----------------------------


secrets


Kubernetes gives sensitive values their own object: the Secret. A Secret is very much like a ConfigMap - it holds key/value pairs that a Pod can read - but it is meant for the values you would not want printed on a screen or committed to git. Kubernetes treats Secrets a little more carefully than ConfigMaps, and just as importantly, using a Secret sends a clear signal to everyone on the team: this is sensitive, handle with care.

So the rule of thumb is simple:


Not sensitive   ->  ConfigMap   (log level, feature flag, page title)
Sensitive       ->  Secret      (password, API key, token, certificate)

Creating a Secret
Lesson
Creating a Secret looks almost exactly like creating a ConfigMap - which is good news, because you already know the shape. You give it a name and one or more key/value pairs, and Kubernetes stores it in the cluster.

The command is kubectl create secret. Secrets come in a few types for special cases (like TLS certificates or private registry logins), but the everyday one - a plain bag of key/value pairs - is called generic. You add each pair with --from-literal, the same flag you used for ConfigMaps:


kubectl create secret generic app-secret --from-literal=token=sup3r-s3cr3t
Reading that left to right: create a generic Secret named app-secret, with one key token whose value is sup3r-s3cr3t. You can pass --from-literal more than once to store several keys in the same Secret:


kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=P@ssw0rd
Once it exists, you list Secrets just like any other object:


kubectl get secrets
Now, one difference from ConfigMaps that will surprise you the first time. Ask to see a specific key's value and you do not get back what you typed. Using the jsonpath output you already know to pull out a single field:


kubectl get secret app-secret -o jsonpath='{.data.token}'
Instead of sup3r-s3cr3t, you get something like c3VwM3ItczNjcjN0. That is not the value being hidden or scrambled beyond recovery - it is the value written in a format called base64. Kubernetes stores every Secret value base64-encoded. The very next lesson is entirely about what that does and does not mean, because it is the most important thing to understand about Secrets. For now, just know: you will see base64 when you read a Secret, and that is expected.

Commands introduced
kubectl create secret generic <name> --from-literal=<key>=<value> - create a Secret from key/value pairs typed on the command line
kubectl get secrets - list the Secrets in the cluster


base64 is not encryption
Lesson
This is the most important lesson in the whole topic, so read it slowly.

When you read the token key a moment ago, you got c3VwM3ItczNjcjN0 instead of sup3r-s3cr3t. It looks scrambled, and it is easy to assume it is now safe - that the value has been locked up somehow. That assumption is wrong, and believing it is how real credentials get leaked.

The value is base64-encoded, not encrypted. Those two words sound similar but mean opposite things for security:

Encryption turns text into something unreadable, and you need a secret key to turn it back. Without the key, you are stuck.
base64 is just a different way of writing the same text, so it survives being stored and copied around cleanly. It needs no key to reverse. Anyone can turn it back with a single, public command.
Here is the proof. Take that encoded string and decode it:



echo c3VwM3ItczNjcjN0 | base64 -d
Out comes sup3r-s3cr3t, the original value, no password required. base64 encoding is a public, reversible format - like writing a word backwards. It is not a lock; it is just a different handwriting. Anyone who can read the Secret can read the value inside it in about two seconds.

base64 encode, no key

base64 decode, no key

sup3r-s3cr3t
plaintext

c3VwM3ItczNjcjN0
encoded

So what actually protects a Secret, if not base64? Three real things, none of which you get for free from the encoding:

RBAC - Kubernetes access rules that decide who is even allowed to read a Secret in the first place. If someone cannot get the Secret, they cannot decode it. This is the main line of defence.
Encryption at rest - a cluster can be configured so Secrets are genuinely encrypted where the cluster stores them, so someone who steals the raw storage still cannot read them.
Not committing Secrets to git - because the value is trivial to decode, a Secret file sitting in a repository is effectively the plaintext password published for anyone with repo access.
The one sentence to carry with you forever: base64 keeps a value tidy, it does not keep it private. Treat anything base64-encoded as if it were written in plain text, because to anyone who wants it, it is.

In the next task you decode a Secret yourself, so this stops being a claim and becomes something you have seen with your own eyes.

Commands introduced
base64 -d - decode a base64 string back to its original text (-d for decode); pipe an encoded value into it to read the plaintext

Viewing Secrets safely
Lesson
Now that you know a Secret's value is one command away from being read, the way you look at Secrets matters. There are two common ways to inspect an object, and for Secrets they behave very differently.

The first is the full dump you already use for everything else:



kubectl get secret app-secret -o yaml
This prints the whole object, and the data section shows every value - base64-encoded, which as you now know is trivial to decode. So this command effectively puts your credentials on the screen. There are good reasons to run it (you might need the encoded value on purpose), but be aware of what you are doing: the moment that output appears in your terminal, it can end up in your scrollback, in a screen recording, in a screenshot pasted into chat, or in a log file. Treat -o yaml on a Secret as printing the password out loud.

The second way is describe, which is built to be safer:



kubectl describe secret app-secret
describe shows you the shape of the Secret - its name, its type, and the names of its keys with the size of each value - but it does not print the values themselves. You will see a line like token: 12 bytes rather than the token. This is exactly what you usually want: confirmation that the right keys exist, without spilling their contents.



kubectl describe secret app-secret

Name:         app-secret
Type:         Opaque
Data
====
token:  12 bytes        <- key name shown, value hidden
So the habit to build is simple. When you just need to check that a Secret exists and has the right keys, reach for describe - it tells you what you need without exposing anything. Only pull the actual values, with -o yaml or a jsonpath read, when you genuinely need them, and be mindful of where that output goes. Never pipe a Secret's value into an application log or paste it into a ticket. A leaked credential is leaked for good, and the only real fix is to rotate it.

Commands introduced
kubectl describe secret <name> - show a Secret's keys and their sizes without printing the sensitive values


A single environment variable
Lesson
In Docker you handed a container its settings on the command line:


docker run -e GREETING=hello nginx:alpine
The -e flag set an environment variable inside the container, and the app read it from its environment. Kubernetes has the same idea, but like everything else here it lives in the Pod's YAML instead of a flag.

Inside a container's spec you can add an env list. Each entry has a name (the variable) and a value (what it holds):


apiVersion: v1
kind: Pod
metadata:
  name: env-demo
spec:
  containers:
    - name: app
      image: busybox
      command: ["sh", "-c", "sleep 3600"]
      env:
        - name: GREETING
          value: hello
When this Pod starts, the process inside sees GREETING=hello in its environment, exactly as if you had passed -e GREETING=hello to docker run.

Two details worth noticing:

env sits under the container, not under the Pod. Each container has its own environment. A Pod with two containers can give each one different variables.
The command line keeps the container alive. busybox would normally run and exit straight away. Handing it sleep 3600 holds it open for an hour so you can exec in and look around. This is the manifest form of giving a container something to do, the same role the image's default command plays for nginx.
The value is always a string. If you want it to hold a number, quote it (value: "8080") so YAML does not turn it into an integer, because environment variables are text either way.

To confirm the variable is really set, exec into the running Pod and print its environment. printenv prints one variable from inside the container:


kubectl exec env-demo -- printenv GREETING
That prints hello, coming straight from the container's own environment.

Commands introduced
printenv NAME - run inside a container with kubectl exec to print one environment variable

An environment variable from a ConfigMap key
Lesson
Writing value: hello straight into the Pod is fine for one throwaway setting, but it undoes the reason ConfigMaps exist. The moment you hard-code a value in the Pod's YAML, that configuration is baked into the Pod. Change it and you have to edit and reapply the Pod, and every Pod that needs the same value carries its own copy. A ConfigMap kept the configuration in its own object so many Pods could share it and you could change it in one place.

So instead of a literal value, a container can pull a variable's value out of a ConfigMap. You swap value for valueFrom and point it at one key in one ConfigMap with configMapKeyRef:



env:
  - name: APP_COLOR
    valueFrom:
      configMapKeyRef:
        name: app-config
        key: APP_COLOR
Read that as: set the environment variable APP_COLOR to whatever the key APP_COLOR holds inside the ConfigMap named app-config. There are three names in play and it helps to keep them straight:

the top name (APP_COLOR) is the variable the container will see
name under configMapKeyRef (app-config) is which ConfigMap to read
key (APP_COLOR) is which entry inside that ConfigMap to read
The variable name and the key name do not have to match. Here they happen to, but you could just as easily map a ConfigMap key called color onto a container variable called APP_COLOR. The left side is what the app reads, the key is what to look up.

The ConfigMap has to exist before the Pod starts. If you reference a ConfigMap or a key that is not there, the Pod will not start. It waits in a pending state, because Kubernetes will not run a container whose configuration is missing. That is a feature: a typo in the ConfigMap name fails loudly at startup instead of handing the app an empty value.

An environment variable from a Secret key
Lesson
Some settings are not colours and region names, they are passwords, API tokens, and connection strings. Those belong in a Secret, not a ConfigMap, for the reasons you already saw: Secrets are handled more carefully and are not the place you would casually print or commit values from.

Feeding a Secret value into a container works exactly like the ConfigMap case, with one word changed. Instead of configMapKeyRef you write secretKeyRef:



env:
  - name: API_KEY
    valueFrom:
      secretKeyRef:
        name: app-secret
        key: API_KEY
This sets the environment variable API_KEY to the value stored under the API_KEY key of the Secret named app-secret. The three names mean the same things they did before: the top name is the variable the container sees, name under secretKeyRef is which Secret, and key is which entry inside it.

Here is the part that trips people up. A Secret stores its values base64-encoded, so if you look at the raw Secret object you see something like czNjcjN0 rather than the real value. But secretKeyRef decodes it for you. The container receives the plain, decoded value in its environment, not the base64 blob. Your app reads API_KEY and gets the real key. The encoding is a storage detail, not something the application has to deal with.

Everything else carries over from the ConfigMap lesson. The Secret must exist before the Pod starts, or the Pod waits rather than running with a missing value. And the variable name in the container does not have to match the key name in the Secret, though matching them keeps things readable.

Loading every key at once with envFrom
Lesson
Pulling keys one at a time with configMapKeyRef is clear, but it gets tedious fast. A ConfigMap that holds ten settings means ten env entries, each naming a key, most of them just repeating the key name on both sides. In Docker you had a shortcut for this: docker run --env-file config.env loaded a whole file of KEY=value lines at once. Kubernetes has the same shortcut.

envFrom loads every key in a ConfigMap (or Secret) as an environment variable in one stroke. Each key becomes a variable name and each value becomes that variable's value:



envFrom:
  - configMapRef:
      name: bulk-config
If bulk-config holds REGION=us-east and TIER=free, the container starts with both REGION and TIER set, no per-key wiring. To do the same with a Secret, use secretRef in place of configMapRef:



envFrom:
  - secretRef:
      name: app-secret
env and envFrom can be used together in the same container. envFrom bulk-loads a ConfigMap, and an env entry can override one of its keys or add a variable the ConfigMap does not have. When names collide, the explicit env entry wins over the envFrom value.

One catch worth knowing. The keys become variable names exactly as written, so they must be valid environment variable names. REGION and DB_HOST are fine. A key with a dot or a dash in it, like my.setting, cannot become an environment variable, and Kubernetes quietly skips it instead of failing. Keys you intend to load with envFrom should look like the UPPER_SNAKE_CASE names you would use for environment variables anyway. Keys meant to be whole files (which you will mount next) can have dots, but those two uses pull in different directions, so keep them separate in your head.

Mounting a ConfigMap as files
Lesson
Environment variables are great for a handful of simple settings. They fall apart the moment the thing you need is a whole configuration file: an nginx.conf, a prometheus.yml, an application.properties. You cannot reasonably stuff a multi-line file into a single environment variable and expect the app to parse it back out.

The other way to get a ConfigMap into a container is to mount it as files. Each key in the ConfigMap becomes a file in a directory inside the container. The file's name is the key, and its contents are the value. The app then reads that file exactly as it would read a config file shipped on disk, none the wiser that it came from a ConfigMap.

This takes two pieces in the Pod spec that work as a pair, the same volume mechanism used for storage:

a volume at the Pod level that says where the data comes from (here, a ConfigMap)
a volumeMount on the container that says where to put it (a path inside the container)


spec:
  volumes:
    - name: config-vol
      configMap:
        name: file-config
  containers:
    - name: app
      image: busybox
      command: ["sh", "-c", "sleep 3600"]
      volumeMounts:
        - name: config-vol
          mountPath: /etc/config
The name (config-vol) is just a label that ties the two halves together: the volume declares it, the mount refers back to it. Mount file-config at /etc/config, and if that ConfigMap has a key settings.conf, the container gets a real file at /etc/config/settings.conf holding that key's value:

key becomes file

key becomes file

Container filesystem

/etc/config/settings.conf

/etc/config/limits.conf

ConfigMap file-config

settings.conf

limits.conf

A big reason to prefer files over environment variables: when you update the ConfigMap, the mounted files update in place inside the running Pod after a short delay, with no restart. Environment variables are read once when the container starts, so changing the ConfigMap does nothing to a running container's environment until you restart the Pod. For configuration that changes while the app runs, files win.

This is the Kubernetes answer to docker run -v, where you bind-mounted a config file into a container. Here the file's contents live in a ConfigMap instead of on the host.

Mounting a Secret as files
Lesson
Secrets mount as files the same way ConfigMaps do, and for the same reason: some sensitive values are not short strings but whole files. A TLS certificate, a private key, a .htpasswd file, a service-account JSON, these are files an app expects to open from a path. Mounting a Secret hands the container exactly that.

The mechanism is identical to the ConfigMap mount, with secret in place of configMap in the volume:



spec:
  volumes:
    - name: secret-vol
      secret:
        secretName: file-secret
  containers:
    - name: app
      image: busybox
      command: ["sh", "-c", "sleep 3600"]
      volumeMounts:
        - name: secret-vol
          mountPath: /etc/secret
Two small differences to note. The field under secret is secretName, not name, which is an easy one to trip over. And just like secretKeyRef decoded the value for an environment variable, the mounted file holds the decoded value. If the Secret stored password as base64, the file at /etc/secret/password contains the real password in plain text, ready for the app to read. The base64 encoding is only how the Secret is stored, never what the container sees.

Each key in the Secret becomes one file in the mount directory, key as the file name, decoded value as the contents, exactly the pattern you saw with ConfigMaps:

decoded into file

decoded into file

Container filesystem

/etc/secret/password

/etc/secret/token

Secret file-secret

password

token

Mounting a Secret as files is often the tidier choice for credentials, since the value never shows up in the environment (where a stray printenv or a crash dump might reveal it) and instead sits in a file the app opens only when it needs it.

--------------------------------

requests and limits

Both problems have the same fix: tell Kubernetes, per container, two numbers.

A request is the amount a container is guaranteed. The scheduler reserves this much on the node before the pod is allowed to run there. It is the floor.
A limit is the ceiling the container is not allowed to cross. Go past it and Kubernetes steps in.

Setting requests
Lesson
A request is what a container is guaranteed. You set it inside the container, next to the image you already know, under a block called resources. Here is the shape of it:


spec:
  containers:
    - name: web
      image: nginx:alpine
      resources:
        requests:
          cpu: "100m"
          memory: "64Mi"
That says: this container needs at least 100m of CPU and 64Mi of memory reserved for it. Two new units just showed up, so let us read them.

CPU is measured in millicores
CPU is counted in millicores, written with an m suffix. One whole CPU core is 1000m. So:

1000m (or just 1) is one full core.
500m is half a core.
100m is a tenth of a core.
Millicores let you hand out slices of a core, which is what most small apps actually need. A quiet web server is happy with 100m.

Memory is measured in bytes, usually Mi
Memory is a number of bytes, but you almost always use a suffix so you are not writing out millions. The one to know is Mi, a mebibyte, which is 1024 x 1024 bytes (about one megabyte). So 64Mi is 64 mebibytes and 128Mi is 128. There is also Gi for gibibytes when you need whole gigabytes, but small apps live comfortably in the Mi range.

Requests are a promise, not a cap
This is the part people trip on: a request does not stop a container from using more. If the node has spare memory, a container that requested 64Mi can climb above 64Mi. The request is only the amount held in reserve for it - the guaranteed floor. The ceiling is a separate setting called a limit, which you will add in a couple of lessons.

Notice the values are written in quotes, like "100m" and "64Mi". That keeps YAML from misreading them, and it is the safe habit to always quote resource amounts.

In the next task you will add a requests block to a real Deployment.

 sample yaml file


apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-tuned
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web-tuned
  template:
    metadata:
      labels:
        app: web-tuned
    spec:
      containers:
        - name: web
          image: nginx:alpine
          resources:
            requests:
              memory: 64Mi
              cpu: 100m


Setting limits
Lesson
A request holds a floor. A limit sets the ceiling - the most a container is allowed to use. You set it right beside requests, in the same resources block, using the same units.



spec:
  containers:
    - name: web
      image: nginx:alpine
      resources:
        requests:
          cpu: "100m"
          memory: "64Mi"
        limits:
          cpu: "250m"
          memory: "128Mi"
Read that container top to bottom. It is guaranteed 100m of CPU and 64Mi of memory (the requests), and it may burst up as far as 250m of CPU and 128Mi of memory, but no further (the limits). The two settings work as a pair: the request is what you always get, the limit is the line you cannot cross.

Requests and limits do different jobs
It is worth keeping the two straight, because they act at different moments.

The request is used once, at scheduling time, to reserve room on a node. It is a promise the node keeps for you.
The limit is enforced continuously, while the container runs. It is a fence the container is held inside.
A limit does not have to equal the request
It is common for the limit to be higher than the request, and that is on purpose. The request is the steady, everyday amount the app needs; the limit gives it headroom to handle a busy spell without letting it run away forever. Setting memory request to 64Mi and limit to 128Mi says "normally this app sits around 64Mi, and it may spike to 128Mi, but that is the hard stop."

You can also set a limit without a request, or a request without a limit - Kubernetes fills in sensible behaviour either way - but setting both is the clear, predictable choice, and the one to reach for.

What actually happens when a container tries to cross its limit is worth a lesson of its own, and that is next. First, in the task, add a limits block alongside the requests you already know.

Going over the limit
Lesson
You have set a ceiling. The obvious question is: what actually happens when a container tries to push past it? The answer is different for memory and for CPU, and knowing which is which will save you a lot of confused debugging later.

Memory over the limit gets the container killed
Memory is not something a container can be gently slowed down on - it either has the bytes or it does not. So when a container tries to use more memory than its limit, Kubernetes kills it. The kernel's out-of-memory killer steps in and stops the container, and Kubernetes records the reason as OOMKilled (short for Out Of Memory Killed).

Container climbs toward its
128Mi memory limit

Tries to cross 128Mi

OOMKilled:
container stopped

Restarted by its controller

If that container is managed by a Deployment (or any controller), it does not stay dead - it is restarted. So a container that keeps overshooting its memory limit shows up as a pod that restarts again and again. When you run kubectl get pods you will see its RESTARTS count climbing, and kubectl describe pod will show the last state as OOMKilled. That is your signal the memory limit is too low for what the app really needs.

CPU over the limit gets throttled, not killed
CPU behaves completely differently. You cannot run out of CPU the way you run out of memory - you can only be made to wait for your turn. So when a container reaches its CPU limit, Kubernetes does not kill it. It throttles it, meaning it holds the container back so it gets no more than its limit. The container keeps running, just slower.

Resource over its limit	What Kubernetes does	Result
memory	OOMKilled, then restarted	hard stop
CPU	throttled	keeps running, just slower
Hold on to that contrast. Too little memory kills your app; too little CPU only makes it slow. If a pod keeps restarting with OOMKilled, raise its memory limit or fix the leak. If an app feels sluggish under load but never crashes, its CPU limit may be too tight.

What if nothing fits?
Here is the part that surprises people. If no node has enough free capacity for the pod's request, the pod is not squeezed on anyway and it is not rejected. It simply sits in the Pending state, waiting, until room appears - because a pod finishes, gets deleted, or a new node joins.

So an oversized request has a real cost: ask for more than any node can spare and your pod never starts, it just hangs in Pending. That is a common and confusing failure, and it is exactly the situation in the scenario that closes this topic. Requests are powerful, but set them to what the app actually needs, not wildly high, or the scheduler will not be able to place the pod at all.


-------------------------------

Why Kubernetes checks your app
Lesson
So far, Kubernetes has judged your app by one simple test: is the container process running or not? If the process is up, the pod counts as fine. If the process exits or crashes, the ReplicaSet under your Deployment notices and starts a fresh pod. That already covers the obvious failure - a container that dies.

But there is a sneakier kind of broken. A container can be perfectly "running" from the outside and still be useless on the inside.

Picture a web app that has hit a deadlock. The process is still alive, so Kubernetes sees a healthy container and leaves it alone. Yet every request hangs forever, because internally the app is stuck. Nothing exited, so nothing gets restarted. The pod sits there, green on paper, serving errors to real users.

There is a second, gentler version of the same gap. When a pod first starts, the container process comes up in a fraction of a second - but the app inside might need several more seconds to load config, warm a cache, or open a database connection before it can actually answer a request. During that window the container is "running" but not yet ready. If Kubernetes starts sending traffic the instant the process exists, those early requests fail.


  container process UP        !=        app actually working
  (what Kubernetes sees)                (what users need)
In both cases the problem is the same: "the process is running" is a weak signal. Kubernetes needs a way to ask the app itself, "are you actually healthy?" and "are you actually ready to serve?" - and to keep asking, over and over, for the whole life of the pod.

That mechanism is called a probe. A probe is a small, repeated health check that Kubernetes runs against your container on a schedule you set. Based on the answer, Kubernetes takes action - restart a hung container, or hold traffic back from one that is not ready yet.

There are three kinds of probe, each answering a different question:

Liveness - is this container still healthy, or is it stuck and in need of a restart?
Readiness - is this container ready to receive traffic right now?
Startup - has this slow-starting container finished coming up yet?

The liveness probe
Lesson
Start with the sneaky failure from the last lesson - the container whose process is still running but whose app is hung. Nothing has exited, so the usual restart never fires. The liveness probe is the tool built for exactly this.

A liveness probe asks one question, on a repeat: "is this container still healthy?" You describe the check, and Kubernetes runs it against the container again and again, every few seconds. As long as the check succeeds, Kubernetes leaves the container alone. When the check fails enough times in a row, Kubernetes decides the container is broken and restarts it - it kills the container and starts a fresh one in the same pod.

yes

no

still under the
failure threshold

enough fails in a row

Liveness probe runs
every few seconds

Check passes?

Container is healthy,
do nothing

Count a failure

Kubernetes restarts
the container

That restart is the whole point. A hung app that would otherwise sit there forever gets automatically killed and replaced with a fresh, working container - no human paged at 3am, no manual kubectl delete. The pod stays; only the container inside it is recreated.

You attach a liveness probe to a container inside the pod template, right next to the image. The simplest and most common form is an HTTP check called httpGet - Kubernetes makes an HTTP request to a path and port on your container and treats any success response as "healthy":


spec:
  containers:
    - name: web
      image: nginx:alpine
      livenessProbe:
        httpGet:
          path: /
          port: 80
This tells Kubernetes: every so often, request / on port 80 of this container. Nginx answers its home page there, so a healthy pod passes. If the app ever stopped answering on that path, the probe would start failing and Kubernetes would restart the container.

A few optional settings tune the timing, and you will see them in describe output: initialDelaySeconds (wait this long before the first check), periodSeconds (how often to check), and failureThreshold (how many fails in a row before acting). The defaults are sensible, so you can leave them off to start. The key structure to remember is the one above: a livenessProbe on the container, with an httpGet naming a path and a port.

The readiness probe
Lesson
Liveness answers "is this container healthy?" and restarts it when the answer turns to no. But there is a different question it does not touch: "is this container ready to serve traffic right now?" A container can be perfectly healthy and still not ready - it is up, it is not stuck, but it is mid-startup, warming a cache or waiting on a database. You would not want a restart here. You just want Kubernetes to wait a moment before sending users to it. That is the job of the readiness probe.

A readiness probe runs the same style of check, on a repeat, but it acts differently on failure. It never restarts the container. Instead it flips a switch called Ready on the pod. While the readiness check is passing, the pod is Ready. While it is failing, the pod is marked Not Ready - and a Not Ready pod is pulled out of its Service's list of backends, so no traffic reaches it. The moment the check starts passing, the pod is Ready again and traffic resumes.

Remember from the Services topic that a Service forwards traffic to the live set of pods matching its selector - its Endpoints. Readiness decides which of those matching pods actually make the cut:

excluded

Service shop
forwards only to Ready pods

pod A: Ready
receives traffic

pod B: Ready
receives traffic

pod C: Not Ready
still warming up, no traffic

Pod C is running and healthy, so nothing restarts it. It is simply held out of rotation until it says it is ready, and then it joins its siblings. Users never hit it while it is half-started.

This is what protects you during a rollout or a scale-up. New pods come up, but the Service keeps sending traffic only to the ones already answering. Nobody gets routed to a pod that cannot yet respond, so you avoid that burst of errors right after a deploy.

You attach a readiness probe just like a liveness one - on the container, next to the image, with the same probe mechanisms. Often the httpGet check is the same path a real health endpoint would live at:



spec:
  containers:
    - name: web
      image: nginx:alpine
      readinessProbe:
        httpGet:
          path: /
          port: 80
A pod can carry both a liveness and a readiness probe at once - they answer different questions and are not in conflict. Liveness keeps a container from staying hung; readiness keeps traffic off a container that is not yet able to serve. In the next task you will add a readiness probe.

The startup probe
Lesson
There is one more health question, and it only matters for a particular kind of app: the slow starter. Some apps take a long time to come up - think of a heavy application that needs thirty or sixty seconds to load before it can answer anything. The startup probe exists to protect those apps from their own liveness probe.

Here is the trap. Suppose you put a liveness probe on a slow app. Liveness starts checking soon after the container launches, sees the app is not answering yet, counts a failure, checks again, fails again, and after a few strikes it does what liveness always does - it restarts the container. The fresh container is just as slow, so it fails the same way and gets restarted again. The pod is stuck in a restart loop and never gets the quiet minute it needed to finish booting. Your liveness probe, meant to save a hung app, is killing a healthy one before it can start.

You could paper over this by cranking up initialDelaySeconds on the liveness probe, but then you are guessing at a fixed delay, and you slow down detection for the whole life of the pod. The startup probe is the clean answer.

A startup probe runs first, during boot, and while it is still running, Kubernetes holds the liveness probe back entirely. The liveness checks do not even begin until the startup probe has succeeded once. So the app gets all the time it needs to come up, and only after it has proven it is up does the normal liveness watch take over.

not yet

yes: app has
finished starting

Container starts

Startup probe runs, retrying,
giving the app time to boot

Startup probe
succeeded once?

Liveness probe takes over
for the rest of the pod's life

You attach it the same way, as a third probe on the container. It uses the same mechanisms as the others - here, an httpGet - and its retry settings set how long the app is allowed to take:



spec:
  containers:
    - name: web
      image: nginx:alpine
      startupProbe:
        httpGet:
          path: /
          port: 80
When to bother: only when an app is genuinely slow to start and you also want a liveness probe on it. A fast-starting app like plain nginx does not need one - you are adding it here purely to practise the shape. The rule of thumb is simple: liveness and readiness for the steady state, startup only to cover a long boot. In the next task you will add a startup probe.

The three probe mechanisms
Lesson
Every probe you have written so far used httpGet, but that is just one of three ways a probe can actually check a container. Liveness, readiness, and startup are the three purposes; the mechanism is how the check is performed. Any of the three purposes can use any of the three mechanisms.

httpGet - make an HTTP request
Kubernetes sends an HTTP GET to a path and port on the container. A response code in the 200 or 300 range counts as a pass; anything else, or no response at all, counts as a fail.



httpGet:
  path: /
  port: 80
Use this for anything that speaks HTTP - which is most web apps and APIs. It is the best choice when your app has (or can add) a health endpoint, because a successful HTTP response is strong proof the app is really handling requests.

tcpSocket - open a TCP connection
Kubernetes just tries to open a TCP connection to a port. If the connection opens, the check passes; if it is refused, it fails. It does not send or read any data.



tcpSocket:
  port: 5432
Use this for things that are not HTTP but do listen on a port - a database, a message queue, a cache. It answers a weaker question ("is something accepting connections on this port?") but for a plain TCP service that is often all you can check.

exec - run a command inside the container
Kubernetes runs a command inside the container. If the command exits with status 0, the check passes; any non-zero exit is a fail. This is the same exit-code convention you know from shell scripting.



exec:
  command:
    - cat
    - /etc/nginx/nginx.conf
Use this when there is no port to poke and no HTTP endpoint - when health means "does this file exist," "does this local script return ok," or any check you can express as a command. It is the most flexible mechanism, because you can check literally anything the container can check about itself.

Choosing one
Speaks HTTP? Reach for httpGet first.
A non-HTTP service on a port (database, cache, queue)? Use tcpSocket.
No port and no HTTP, but you can test health with a command? Use exec.
The purpose and the mechanism are independent choices. A readiness probe might use httpGet, a liveness probe on the same pod might use exec, and a startup probe might use tcpSocket - whatever fits what each check needs to learn. In the next task you will write a probe that uses exec.

cat > /root/exec-probe.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: checker
spec:
  replicas: 1
  selector:
    matchLabels:
      app: checker
  template:
    metadata:
      labels:
        app: checker
    spec:
      containers:
        - name: web
          image: nginx:alpine
          livenessProbe:
            exec:
              command: ["cat", "/etc/nginx/nginx.conf"]
EOF


---------------------------------------------

persistenc volume and pvc

emptyDir - a scratch volume for the Pod
Lesson
The simplest volume in Kubernetes is called emptyDir. The name is literal: when the Pod starts, Kubernetes creates an empty directory for it, and mounts that directory into your container at a path you choose. Your container writes into that path like any normal folder.

What makes emptyDir different from writing to the Pod's ordinary filesystem is not how long it lives, because it dies with the Pod just the same. What it gives you is a clean, shared piece of scratch space that belongs to the Pod as a whole rather than to one container. If a Pod runs two containers, both can mount the same emptyDir and pass files to each other through it. That is the main reason to reach for it: a common scratchpad.

Pod

mounts at /data

mounts at /data

app

Volume: cache
emptyDir

sidecar

That shared cache volume lives exactly as long as the Pod. Delete the Pod and it is gone.

You define an emptyDir in two places in the Pod's manifest, and this same two-part shape is how every volume works, so it is worth learning now. First you list the volume under spec.volumes, giving it a name and a type. Then, inside a container, you list a volumeMounts entry that refers to that name and says which path to mount it at. The volumes entry says what the storage is; the volumeMounts entry says where in the container it appears.


apiVersion: v1
kind: Pod
metadata:
  name: scratch-pod
spec:
  containers:
    - name: app
      image: busybox
      command: ["sleep", "3600"]
      volumeMounts:
        - name: cache
          mountPath: /data
  volumes:
    - name: cache
      emptyDir: {}
Read it from the bottom up. The Pod has one volume named cache, of type emptyDir (the {} just means "use the defaults"). The container mounts the volume named cache at /data. So anything the container writes under /data lands in the emptyDir volume. The sleep 3600 keeps this busybox container alive for an hour so you have time to exec into it and poke around.

Because emptyDir still dies with the Pod, it is not for data you care about keeping. It is for temporary work: a cache, a place to unpack a file, a buffer two containers share. In the next task you add one to a Pod and write a file into it, then in a later lesson you switch to storage that actually survives.

PersistentVolumes and PersistentVolumeClaims
Lesson
emptyDir solved scratch space, but it still dies with the Pod. For data that must outlive the Pod - a database's files, uploaded content, anything you would be upset to lose - you need storage that exists on its own, apart from any Pod. Kubernetes gives this to you through two objects that work as a pair: the PersistentVolume and the PersistentVolumeClaim.

The names are long, so pin down what each one is.

A PersistentVolume, or PV, is a real piece of storage in the cluster. It could be a disk on a cloud provider, an NFS share, or, on your kind cluster, a folder on the node. The important thing is that a PV is not part of any Pod. It exists in its own right, and it keeps its data whether or not any Pod is currently using it.

A PersistentVolumeClaim, or PVC, is your request for storage. In it you say what you need - roughly this much space, used in this way - and hand it to the cluster. The cluster finds or creates a PV that satisfies the request and connects the two. Once that happens the claim is Bound to a volume, and your Pods use the claim, never the PV directly.

A useful real-world picture: the PVC is like a request slip you hand to a storage clerk - "I need a locker, about this big". The PV is the actual locker the clerk assigns you. You only ever deal with your claim slip; the clerk handles which locker backs it. That separation is the whole point. Your Pod asks for storage by claim, and it does not need to know or care what disk is really behind it.

uses

bound to

Pod

PVC
your request
I need 100Mi

PV
real storage
a folder on the node

Now, who creates the PV? You could create one by hand, but on most clusters you do not have to, and that is thanks to something called a StorageClass, which you will meet at the end of this topic. Your kind cluster ships with a default StorageClass already set up. When you create a PVC and do not name a particular class, that default class automatically provisions a matching PV for you. This is called dynamic provisioning: you create only the claim, and the volume behind it is created for you.

One detail that trips up beginners: on kind, the default StorageClass waits for a consumer. It does not build the volume the instant you create the claim - it waits until a Pod actually uses that claim, and only then provisions the storage and binds them. So a freshly created PVC sits in Pending on purpose, and it flips to Bound the moment a Pod mounts it. That is why you will write the PVC in one lesson and see it bind in the next, once a Pod puts it to use.


A PersistentVolumeClaim is just another object you describe in a manifest and apply with kubectl apply -f, exactly like the Pods and Deployments you have already been writing. Here is a small one:



apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 100Mi
Walk through the three things in the spec.

accessModes says how the storage may be attached. ReadWriteOnce means the volume can be mounted read-write by Pods on a single node. It is the common default and the right choice for a single database or app writing its own files, so use it unless you have a specific reason not to.

resources.requests.storage is how much space you are asking for. Here it is 100Mi, a hundred mebibytes, which is plenty for these exercises. Keep it small - you are on a tiny practice cluster, not provisioning a real disk.

And notice what is not there: no storageClassName. Leaving it out is deliberate. When you omit it, the cluster uses its default StorageClass, and on kind that default class dynamically provisions a PersistentVolume to back your claim. If you were to name a class instead, that class would handle it. For everything in this topic, leaving it unset is exactly what you want.

After you apply the manifest, check on the claim:



kubectl get pvc
That lists your PVCs with a STATUS column. On kind, the default StorageClass waits for a consumer, which means the volume is not created until a Pod actually uses the claim. So right after you create the PVC it reads Pending, and that is normal here, not an error. As soon as a Pod mounts it (the next lesson), the storage is provisioned and the claim moves to Bound. Bound means a PersistentVolume was created and tied to your claim, and the storage is ready to use.

Commands introduced
kubectl get pvc - list PersistentVolumeClaims in the current namespace, with the STATUS column showing whether each one is Bound

Mounting a PVC into a Pod
Lesson
A Bound claim on its own does nothing useful yet - it is storage waiting to be used. To actually write to it, a Pod has to mount it, and this uses the very same two-part volume shape you learned for emptyDir. The only thing that changes is the type of the volume.

With emptyDir, the volume entry said emptyDir: {}. To use your claim instead, the volume entry points at the PVC by name with persistentVolumeClaim:



apiVersion: v1
kind: Pod
metadata:
  name: pvc-pod
spec:
  containers:
    - name: app
      image: busybox
      command: ["sleep", "3600"]
      volumeMounts:
        - name: store
          mountPath: /data
  volumes:
    - name: store
      persistentVolumeClaim:
        claimName: data-pvc
Compare it to the emptyDir Pod and the difference is one block. The Pod still declares a volume (here named store) and the container still mounts it at a path (/data). But now the volume is not throwaway scratch space - it is your data-pvc claim, backed by a PersistentVolume that lives outside the Pod. Everything the container writes under /data goes onto that volume.

volume store

container app
writes to /data

Volume: store

PVC data-pvc

PV
real storage

That is the whole mechanism. claimName ties the Pod's volume to your request slip, the cluster already bound that slip to a real volume, and so the container's /data is now backed by storage that does not belong to the Pod. In the next task you mount data-pvc into a Pod and write a file to it. The lesson after that is where it pays off: you delete the Pod and the file is still there.



This is the lesson everything so far was building toward. You have a file sitting on a PersistentVolume through your data-pvc claim. Now watch what happens when the Pod that wrote it goes away.

Delete the Pod. Not the claim, just the Pod:



kubectl delete pod pvc-pod
When you did this earlier with a plain emptyDir, or with a file written to the Pod's own filesystem, the data went with the Pod. This time it does not. The claim and the PersistentVolume behind it are separate objects - deleting the Pod does not touch them. Your file is still on the volume, quietly waiting.

Prove it by starting a brand new Pod that mounts the same claim:

deleted

Old Pod: pvc-pod
wrote the file

Pod gone

New Pod: pvc-pod-2
reads the file

PVC data-pvc

PV
file still here

The new Pod references claimName: data-pvc exactly as before. When it comes up and you look under /data, the file the first Pod wrote is still there, untouched, even though the Pod that created it no longer exists. The storage never belonged to either Pod. It belongs to the claim, and the claim outlives any Pod that uses it.

That is the entire promise of a PersistentVolumeClaim. Pods come and go - they get deleted, rescheduled, rolled out, restarted - and the data stays put because it lives on a volume that is not tied to the Pod's lifecycle. This is why a database in Kubernetes stores its files on a PVC and never on the Pod's own filesystem. In the next task you delete the Pod, bring up a new one on the same claim, and confirm your file is still there.

-----------------------------------------------

When a pod has more than one container
Lesson
Back in the Pods topic you learned that a pod is usually a thin wrapper around a single container, and almost every pod you have built since has held exactly one. That is the normal case, and it is the right default.

But a pod is allowed to hold more than one container, and there are a few real situations where you want that. This lesson is about when - and, just as important, when not.

What the containers in a pod share
The reason a multi-container pod is useful comes down to what the containers inside one pod share with each other. Every container in the same pod:

shares the same network - they reach each other on localhost, and they share one IP address on the cluster network.
can share the same storage - mount one volume into two containers and both see the same files. You met emptyDir volumes in the Storage topic, and that is exactly what you will share here.
shares the same lifecycle - they are scheduled onto the same node together, and they start and stop as a unit. Delete the pod and all of its containers go with it.
That tight coupling is the whole point. Two containers in one pod are not two separate things that happen to sit together. They are two parts of one thing that must live and die together.

When to use it, and when not
Put a second container in a pod only when it is a helper glued to the main app - something that reads the same files, sits on the same network, and has no reason to exist without the app. A log shipper that reads the app's log files. A small proxy in front of the app. A setup step that prepares data before the app starts.

Do not put two unrelated apps in one pod just to keep them together. A web frontend and a separate API are two applications. They scale differently, update on their own schedules, and fail independently, so each one belongs in its own pod - later, its own Deployment. Cramming them into one pod takes all of that away: you can no longer scale, update, or restart one without the other.

A good test to remember: if you would ever want to scale, update, or restart the two containers separately, they do not belong in the same pod.

The next two lessons cover the two most common multi-container shapes, init containers and sidecars.

Init containers
Lesson
Sometimes your app needs a job done before it starts. A directory has to be created, a config file fetched, some data seeded into a volume. You could try to cram that setup into the app container's own startup, but that mixes "prepare the environment" with "run the app" and makes both harder to reason about.

Kubernetes gives you a cleaner tool: an init container. An init container runs to completion BEFORE your app container starts. It does its setup job, exits, and only then does the main container run.

You list init containers under initContainers in the pod spec, right next to the normal containers:



apiVersion: v1
kind: Pod
metadata:
  name: web
spec:
  initContainers:
    - name: setup
      image: busybox
      command: ["sh", "-c", "echo ready > /work/status.txt"]
      volumeMounts:
        - name: shared
          mountPath: /work
  containers:
    - name: app
      image: busybox
      command: ["sh", "-c", "sleep 3600"]
      volumeMounts:
        - name: shared
          mountPath: /work
  volumes:
    - name: shared
      emptyDir: {}
Here the init container setup writes a file into a shared emptyDir volume, then exits. Once it has finished, the app container starts with that file already waiting for it in /work.

The order is strict, and a picture helps:

initContainer: setup
runs, does its job, exits

container: app
starts, runs for the pod's life

Two rules matter:

Init containers run in order, one at a time, and each must finish before the next starts. The app containers only start once every init container has completed successfully.
If an init container fails, the pod does not move on. Kubernetes keeps retrying it, and your app container never starts until it succeeds. That is a feature: it stops the app from running against a half-prepared environment.
You can watch this with commands you already know. kubectl get pod shows an Init:0/1 status while an init container is still running, and kubectl describe pod lists init containers separately from the app containers.

One new command you will need: when a pod has more than one container, kubectl exec has to know which one you mean. You pick it with -c:



kubectl exec web -c app -- cat /work/status.txt
Without -c, exec targets the first container, which is not always the one you want. In a multi-container pod, always name the container with -c.

Commands introduced
kubectl exec <pod> -c <container> -- <command> - run a command inside a specific container of a multi-container pod

The sidecar pattern
Lesson
An init container does its job and exits before your app runs. But some helpers need to run the whole time the app is running, right beside it. That shape has a name: the sidecar pattern.

A sidecar is a second container in the pod that runs ALONGSIDE the app for the pod's entire life. It is not the main app, and it is not one-off setup. It is a long-running helper that supports the app while it works. Because it lives in the same pod, it shares the app's network and can share its files.

Think of a motorcycle with a sidecar attached. The motorcycle is the app, the thing you actually came for. The sidecar is bolted to its side, goes everywhere the motorcycle goes, and exists only to help. It is a separate seat, but it is not a separate journey.

Common real sidecars:

A log shipper that reads the log files the app writes into a shared volume and forwards them somewhere central.
A proxy that sits on the pod's network and handles traffic in and out of the app.
A content sync helper that pulls fresh files into a shared volume that the app then serves.
Here is the shape - two containers listed side by side under containers, both running for the life of the pod:

Pod

container: app
main workload

shared volume + localhost

container: log
sidecar helper

The manifest is just a containers list with two entries:



spec:
  containers:
    - name: app
      image: nginx:alpine
    - name: sidecar
      image: busybox
      command: ["sh", "-c", "while true; do echo tick; sleep 10; done"]
The difference from an init container is only about timing. An init container runs first and exits; a sidecar runs the whole time next to the app. Same idea of a helper inside the pod, different point in the lifecycle.

When both containers are up, kubectl get pod shows 2/2 in the READY column - two of two containers ready - instead of the 1/1 you have seen on every single-container pod so far.

Sharing data between containers
Lesson
You have now seen two containers in one pod, but you have not yet made them actually work together. The usual way two containers in a pod cooperate is through a shared volume: one container writes files into it, the other reads them out.

This builds directly on the emptyDir volume from the Storage topic. An emptyDir is a scratch volume that lives as long as the pod does. On a single-container pod it gave one container some temporary space. The new idea here is small but powerful: mount that SAME volume into two containers, and both see the same files.

A volume is defined once at the pod level, then mounted into each container that wants it:



spec:
  containers:
    - name: writer
      image: busybox
      command: ["sh", "-c", "echo hello > /data/message.txt; sleep 3600"]
      volumeMounts:
        - name: shared
          mountPath: /data
    - name: reader
      image: busybox
      command: ["sh", "-c", "sleep 3600"]
      volumeMounts:
        - name: shared
          mountPath: /data
  volumes:
    - name: shared
      emptyDir: {}
Follow the wiring, because this is the whole pattern:

One volume named shared is declared under volumes at the bottom. It belongs to the pod, not to any single container.
Both containers mount that same shared volume with a volumeMounts entry. They could even mount it at different paths, but here both use /data for simplicity.
The writer writes a file into /data. Because reader mounts the same volume, that file appears in reader's /data too. They are looking at the same storage, not two separate copies.
This is exactly how a sidecar does real work. The app writes its logs into a shared volume, and the log-shipper sidecar reads them from the same volume and forwards them. Same volume, two containers, one writes and one reads.

To prove the reader can see what the writer wrote, exec into the reader container specifically and read the file:



kubectl exec mypod -c reader -- cat /data/message.txt
Remember the -c. It makes sure you are looking inside the reader, not the writer.

cat > /root/share.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: sharebox
spec:
  containers:
    - name: writer
      image: busybox
      command: ["sh", "-c", "echo 'hello from writer' > /data/message.txt && sleep 3600"]
      volumeMounts:
        - name: shared
          mountPath: /data
    - name: reader
      image: busybox
      command: ["sh", "-c", "sleep 3600"]
      volumeMounts:
        - name: shared
          mountPath: /data
  volumes:
    - name: shared
      emptyDir: {}
EOF
kubectl apply -f /root/share.yaml
kubectl wait --for=condition=Ready pod/sharebox --timeout=60s

kubectl exec sharebox -c reader -- cat /data/message.txt

It prints hello from writer — both containers are looking at the same emptyDir storage, so the reader sees exactly what the writer wrote.

---------------------------------

What is a Job
Lesson
A Job runs a Pod until the work inside it completes successfully, then stops. That is the whole idea. A Deployment asks "are the right number of Pods still up?" A Job asks a different question - "did the task finish cleanly?" - and once the answer is yes, it is done and does not start the Pod again.

You write a Job the same way you write anything else in Kubernetes, as a manifest you apply with kubectl apply -f. It looks a lot like a Pod, but the Pod lives inside a template, and the top of the file says kind: Job with the batch/v1 apiVersion that Jobs use:



apiVersion: batch/v1
kind: Job
metadata:
  name: hello
spec:
  template:
    spec:
      containers:
        - name: hello
          image: busybox
          command: ["sh", "-c", "echo hello from a job"]
      restartPolicy: Never
Two things in there are new and both matter.

The template is the Pod the Job runs. Everything under spec.template.spec is an ordinary Pod spec - the same containers and images you already know. The Job takes that template and creates a Pod from it to do the work.

The restartPolicy must be Never or OnFailure for a Job. A normal Pod defaults to Always, which means "if the container exits, start it again" - the very behaviour a run-to-completion task must not have. Kubernetes will reject a Job whose template says Always, so you set it explicitly. Never means let the container exit and leave it. OnFailure means retry only if it fails.

When you apply this, the Job creates a Pod, the Pod runs your command, the command prints its line and exits with code 0, and the Job records one successful completion. Ask for the Job and you can see that:



kubectl get job hello


NAME    COMPLETIONS   DURATION   AGE
hello   1/1           4s         10s
The COMPLETIONS column is how you read a Job's health. 1/1 means one successful run out of one wanted - the task is done. This is the opposite of a server, where reaching a finished state would be a problem. For a Job, 1/1 is exactly what success looks like.

The Pod the Job created sticks around after it finishes, sitting in the Succeeded phase, so you can still read its logs with kubectl logs to see what the task printed. The Pod is kept as a record, not restarted.

Commands introduced
kubectl get job <name> - show a Job and its completion count

Completions and parallelism
Lesson
The Job you ran did one thing once. Often a batch task needs to run more than once - process ten items, run the same worker five times - and a Job can do that too, with two fields that control how many runs happen and how many happen at the same time.

The first is completions. It tells the Job how many successful runs you want in total. Set completions: 3 and the Job is not done until three Pods have each finished cleanly. You saw the count already in the COMPLETIONS column - with completions set to 3 it counts up 0/3, 1/3, 2/3, 3/3, and only at 3/3 is the Job finished.



apiVersion: batch/v1
kind: Job
metadata:
  name: batch
spec:
  completions: 3
  template:
    spec:
      containers:
        - name: worker
          image: busybox
          command: ["sh", "-c", "echo doing one unit of work"]
      restartPolicy: Never
By default a Job runs its Pods one after another - it starts one, waits for it to finish, starts the next. The second field, parallelism, changes that. It says how many Pods may run at the same time. Set parallelism: 2 alongside completions: 3 and the Job runs two Pods at once, and as each finishes it starts another until three have completed.



   completions: 3, parallelism: 1        completions: 3, parallelism: 2

   [run] -> [run] -> [run]               [run] [run]
    done    done     done                  \    /  -> [run]
   one at a time                          two at a time, then the last
A good way to hold the two apart: completions is how much work there is in total, and parallelism is how many workers chip away at it at once. Leave parallelism out and it defaults to 1, meaning one at a time. Leave completions out and it defaults to 1, meaning a single run - which is the plain Job you already built.

You do not need large numbers to feel this. On a small cluster keep these in the low single digits. The point is the shape - a Job can be one run or many, sequential or side by side, and you decide with these two fields.

What is a CronJob
Lesson
A Job runs a task once, when you apply it. But most of the real tasks from the first lesson - the nightly backup, the report, the cleanup - are not one-off. They need to happen again and again, on a schedule, without you standing there to apply a Job each time.

That is a CronJob. A CronJob is a Job on a timer. You give it a schedule and a Job template, and Kubernetes creates a fresh Job from that template every time the schedule fires. Think of it as the thing that sits and watches the clock, and hands off to a Job whenever the moment arrives.

CronJob waiting
The CronJob sits and watches the clock, doing nothing until the schedule matches.

Schedule fires
Kubernetes creates a Job from the template. The Job runs a Pod, and the task finishes.

Schedule fires again
Kubernetes creates another Job. It runs another Pod, and that task finishes too.

The name comes from cron, the classic scheduler on Linux. The schedule is written in cron's format - five fields separated by spaces that say when to run:

Position	Field	Range
1	minute	0 - 59
2	hour	0 - 23
3	day of the month	1 - 31
4	month	1 - 12
5	day of the week	0 - 6 (Sunday is 0)
A * in a field means "every value" of that field. So * * * * * means every minute of every hour of every day. You will read these fields closely in the next lesson - for now, just know the schedule is a five-field string.

A CronJob manifest wraps a Job template inside a jobTemplate, and adds the schedule at the top. It uses the same batch/v1 apiVersion:



apiVersion: batch/v1
kind: CronJob
metadata:
  name: report
spec:
  schedule: "*/5 * * * *"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: report
              image: busybox
              command: ["sh", "-c", "date"]
          restartPolicy: Never
Read it from the outside in. The CronJob has a schedule. Inside it, the jobTemplate is a Job - the same kind of Job you already built. Inside that, the template is the Pod the Job runs. It is nesting you have seen before, just one layer deeper, because a CronJob makes Jobs and a Job makes Pods.

You apply it like anything else, and then you can list it:



kubectl get cronjob report


NAME     SCHEDULE      SUSPEND   ACTIVE   LAST SCHEDULE   AGE
report   */5 * * * *   False     0        <none>         8s
The CronJob exists immediately and shows its schedule. It will not create its first Job until the schedule next fires, so a brand-new CronJob often shows <none> under LAST SCHEDULE for a while. That is normal - the object is registered and waiting for its time.

Commands introduced
kubectl get cronjob <name> - show a CronJob and its schedule

Reading a cron schedule
Lesson
The five-field schedule is the one genuinely new piece of syntax in this topic, so it is worth slowing down and learning to read it, because you will meet it whenever people schedule work. Here are the fields again, in order, left to right:



  minute  hour  day-of-month  month  day-of-week
    0-59  0-23     1-31        1-12      0-6
You read a schedule field by field and ask, for each one, "which values make this fire?" A number means exactly that value. A * means every value. The task runs at a moment only when all five fields agree that the moment matches.

Start with the simplest and build up.

* * * * * - every field is "every value," so this runs every minute, all the time. Handy for a demo, rarely what you want in real life.

0 * * * * - the minute is fixed at 0 and the rest are every value, so this runs when the minute is 0 of every hour. That is once an hour, on the hour - at 1:00, 2:00, 3:00, and so on.

0 2 * * * - minute 0 and hour 2, every day. This runs once a day, at 2:00 in the morning. This is the classic nightly-backup schedule.

30 8 * * 1 - minute 30, hour 8, and day-of-week 1 (Monday). This runs at 8:30 on Mondays only. A weekly report.

There is one shorthand worth knowing because it is everywhere: */N in a field means "every N." So */5 in the minute field means every 5 minutes, and */5 * * * * runs every five minutes around the clock. That is the schedule you used in the last task. Likewise */10 * * * * is every ten minutes.

A quick way to sanity-check a schedule you are handed: read it as a sentence. 0 2 * * * reads as "at minute 0, hour 2, every day" - so, 2am daily. */15 * * * * reads as "every 15 minutes, every hour, every day." If the sentence matches what you meant, the schedule is right.

Two common mistakes to avoid. The first field is minutes, not seconds - cron does not go finer than one minute, so you cannot schedule something "every 30 seconds" this way. And the fields are always in that fixed order

minute first, not hour - so 2 0 * * * is not 2am, it is minute 2 of midnight (00:02). When a schedule fires at the wrong time, a swapped minute and hour is the usual culprit.

---------------------------------------------------------

A multi-node cluster
Lesson
Every cluster you have built so far had a single node. One machine ran the control plane and also ran all of your pods. That was perfect for learning

it starts fast and it is easy to reason about. But it hides something important, because a real cluster is many machines, and some of the most useful Kubernetes behaviour only shows up once you have more than one.
The topic you are starting is about running one pod on every node. On a single-node cluster that idea is invisible - one node, one pod, nothing to see. To watch pods spread across a cluster, you first need a cluster with more than one node. So the very first thing you will do here is build one.

More than one node with a config file
You already know kind create cluster makes a one-node cluster. To ask for more nodes, you hand kind a small configuration file that lists the nodes you want and what role each one plays. That file is already written for you on this machine, at the path /root/kind-multinode.yaml, and it describes a three-node cluster:



  control-plane   runs the "brain" of the cluster
  worker          runs your pods
  worker          runs your pods
One control-plane node holds the parts that make decisions - the API server kubectl talks to, the scheduler, and the record of what should be running. Two worker nodes are the machines that actually run your pods. This split is exactly how real clusters are built, just shrunk down to fit one laptop-sized environment.

Creating it
You create this cluster the same way as before, but you point kind at the config file with the --config flag:



kind create cluster --config /root/kind-multinode.yaml
kind reads the file, starts one container per node, installs Kubernetes across all three, and joins them into a single cluster. It takes a little longer than a single-node cluster because there is more to start, but the node image is pre-loaded so nothing large has to download.

When it finishes, you can list the machines in the cluster:



kubectl get nodes
You should see three nodes - one whose role is control-plane and two workers - and after a short wait each one reports Ready. That is the cluster you will use for the rest of this topic.

One practical note: because starting three nodes takes a while, this machine boots with that cluster already created from the same config file. Running the create command therefore reports that the cluster already exists instead of building a second one on top of it. In the next step you will run it, then confirm all three nodes are Ready.

Commands introduced
kind create cluster --config /root/kind-multinode.yaml - create a multi-node cluster from a config file
kubectl get nodes - list the nodes in the 

Why one pod per node
Lesson
Now that you have a cluster with more than one node, here is a kind of workload you could not properly run before. Some jobs are not about your app at all - they are about the machines the app runs on. They need to be present on every node, one copy each, no more and no fewer.

Think about the tools that watch a fleet of machines:

A log collector that reads the log files on a node and ships them somewhere central. Every node writes logs, so every node needs a collector.
A monitoring agent that reports a node's CPU, memory, and disk. You want that reading from each node, or you are blind to the ones you missed.
A networking helper that sets up how pods on a node reach the network. A node without it cannot run pods correctly.
Notice the shape of all three. The right number of copies is not a number you pick - it is however many nodes you have. Two nodes, two copies. Five nodes, five copies. Add a node next week, and that new node needs its own copy the moment it joins

What is a DaemonSet
Lesson
A DaemonSet is the object that runs one pod on every node. You do not give it a replica count. You give it a pod template, and it makes sure each eligible node has exactly one copy of that pod - no more, no fewer. The count takes care of itself, because it is simply the number of nodes.

That is the whole idea. Where a Deployment says "keep N copies running somewhere," a DaemonSet says "keep one copy running on each node." It is the right tool for the per-node agents from the last lesson.

What the manifest looks like
A DaemonSet manifest is close to a Deployment manifest, with one telling difference - there is no replicas field, because you never choose a count. Like a Deployment, it is an apps/v1 object and carries a selector and a pod template:



apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-agent
spec:
  selector:
    matchLabels:
      app: node-agent
  template:
    metadata:
      labels:
        app: node-agent
    spec:
      containers:
        - name: agent
          image: busybox
          command: ["sleep", "3600"]
Read it top to bottom. kind is DaemonSet. The selector.matchLabels and the template labels match, the same rule you have followed since ReplicaSets - the DaemonSet finds its pods by the label it stamps on them. The template is an ordinary pod blueprint. Here it runs busybox with a sleep command so the pod stays alive, standing in for a real agent that would sit on the node doing its job.

The one thing missing, on purpose, is replicas. There is nowhere to type a number, because the DaemonSet works out how many pods to run by counting the nodes.

Looking at a DaemonSet
You apply the file with kubectl apply -f, just like every other manifest. You list DaemonSets with:



kubectl get daemonset
(ds is the short name, so kubectl get ds works too.) The output has columns worth knowing. DESIRED is how many pods it wants - one per eligible node. CURRENT and READY are how many exist and how many are up. When a DaemonSet is healthy, READY matches DESIRED. In the next task you will create one and watch those numbers line up.

Commands introduced
kubectl get daemonset - list DaemonSets (ds is the short name)

DaemonSets and new nodes
Lesson
The best part of a DaemonSet is what happens when the cluster changes size. Because a DaemonSet aims for one pod per node rather than a fixed count, it reacts to nodes coming and going all by itself.

Add a node to the cluster, and the DaemonSet notices there is now a node with no copy of its pod, and it starts one there straight away. You do not edit anything. Remove a node, and the pod that lived on it simply goes with it, and the desired count drops by one. The rule the DaemonSet follows is always the same - every node gets one - so it keeps holding to that rule no matter how the fleet grows or shrinks.

This is exactly why a DaemonSet is the right home for node-level agents. A new machine joins your cluster at 3am, and its log collector and monitoring agent are already running on it before anyone wakes up, because the DaemonSets that own them placed a pod the moment the node appeared.

"Eligible" nodes and the control-plane
You may have noticed the careful phrase one pod per eligible node. When you checked your DaemonSet, its desired count was two, not three - even though the cluster has three nodes. The two workers each got a pod, but the control-plane node did not. That is on purpose.

The control-plane node is meant to run the cluster's brain, not general workloads, so it carries a mark that tells the scheduler "do not place ordinary pods here." Your DaemonSet respected that mark and skipped it, which is why the count is two. That is normal and usually what you want - most agents only need to be on the nodes that run your apps.

If you ever did need an agent on the control-plane too - a monitoring agent that should watch every machine, say - you can tell its pod it is allowed to run there, and then the DaemonSet would place a pod on all three nodes. You do not need that for the tasks here. The point to carry forward is simple: a DaemonSet covers every eligible node automatically, and by default the control-plane is left out.

---------------------------------------

What is a StatefulSet
Lesson
A StatefulSet is an object that runs a set of pods, just like a Deployment does, but with one promise the Deployment never makes: each pod gets a stable, predictable name, and it keeps that name for its whole life, even across restarts.

Instead of the random suffixes a Deployment hands out, a StatefulSet names its pods by counting from zero. A StatefulSet called web with three replicas always produces exactly these pods:

StatefulSet web
replicas: 3

pod web-0

pod web-1

pod web-2

The names are not random and they are not a coincidence. They are <statefulset-name>-<number>, starting at 0. And here is the part that matters: if web-1 crashes, its replacement is also called web-1. Not a new random name - the same name, back again. The identity is stable. A pod that returns is recognised as the same member it was before it left.

Compare the two side by side:

× Deployment web-app
web-app-7d9f8c-abcde
web-app-7d9f8c-xk2p9
web-app-7d9f8c-q4m7z
Random, throwaway names
× StatefulSet web
web-0
web-1
web-2
Stable, ordered names
Everything you already learned about pods still applies. A StatefulSet pod is an ordinary pod running an ordinary container - you can kubectl logs it, kubectl exec into it, and it shows up in kubectl get pods like any other. The only difference is the naming, and the guarantees that come with it.

In its manifest a StatefulSet looks a lot like a Deployment: it has a replicas count, a selector, and a pod template describing the container. Two fields are new. There is a serviceName, which points at a companion Service the StatefulSet requires (you will meet it in the next lesson), and later you will add a volumeClaimTemplates section that gives each pod its own storage. For now, the one idea to hold on to is the naming: NAME-0, NAME-1, NAME-2, stable for life.

You will create one shortly. First you need the companion Service that a StatefulSet cannot run without, so that comes next.

The headless Service
Lesson
A StatefulSet gives each pod a stable name. But a name is only useful if something can reach the pod by it. That is the job of a special Service, and a StatefulSet will not run properly without one.

Think back to a normal Service. When you created a ClusterIP Service, it took one steady virtual IP and spread traffic across all the matching pods. That is perfect for interchangeable pods - you do not care which one answers. But it is the opposite of what a stateful app wants. If you need to talk to the primary database specifically, a load balancer that hides the pods behind a single IP and picks one at random is no help at all.

So StatefulSets use a headless Service. A headless Service is a Service with one field set:

yaml

  spec:
    clusterIP: None
Setting clusterIP to None tells Kubernetes: do not give this Service a virtual IP, and do not load-balance. Instead, hand out a stable DNS name for each individual pod. With a headless Service in place, every pod in the StatefulSet gets its own address you can rely on:

web-0.web.default.svc.cluster.local
web-1.web.default.svc.cluster.local
web-2.web.default.svc.cluster.local
Every one of those names is built from the same parts. Reading web-0.web.default.svc.cluster.local from left to right:

Part	Value	What it is
Pod name	web-0	the stable pod name
Service name	web	the headless Service's name
Namespace	default	the namespace the Service lives in
Record type	svc	marks this as a Service record
Cluster domain	cluster.local	the cluster's DNS suffix
Now anything in the cluster can reach one specific member by name - web-0 always means the same pod, wherever it happens to be running. That is exactly what a database cluster needs so its members can find each other and so clients can address the primary directly.

The StatefulSet is wired to its headless Service through the serviceName field in the StatefulSet manifest. That field must match the name of the headless Service, and the Service must exist. This is why a StatefulSet always comes as a pair: the headless Service that provides the per-pod DNS names, and the StatefulSet that provides the pods. You will create the Service first, then the StatefulSet that points at it.

A headless Service is a normal Service with one deliberate line: clusterIP: None. Write it and apply it.

bash


cat > /root/headless.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  clusterIP: None
  selector:
    app: web
  ports:
    - port: 80
EOF
kubectl apply -f /root/headless.yaml
Confirm the cluster sees it as headless.

bash


kubectl get svc web
The CLUSTER-IP column reads None — no virtual IP, no load balancing. Instead of one address for the group, this Service will give each StatefulSet pod its own stable DNS name, which is exactly why the StatefulSet in the next task requires it.


The StatefulSet points at the headless Service through serviceName and asks for two replicas. This is the topic's first nginx:alpine pod, so the apply gets its own step.

bash


cat > /root/web.yaml <<'EOF'
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: web
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: nginx:alpine
          ports:
            - containerPort: 80
EOF
kubectl apply -f /root/web.yaml
Wait for the rollout — a StatefulSet starts web-0 first and only begins web-1 once web-0 is ready.

bash


kubectl rollout status statefulset/web --timeout=120s
Look at the pods it produced.

bash


kubectl get pods -l app=web
No random suffixes: the pods are web-0 and web-1, numbered from zero in creation order, and those names will survive restarts.


Per-pod storage with volumeClaimTemplates
Lesson
Stable names solve half the problem. The other half is storage. A database pod is only useful if its data is still there when it restarts, and if no other pod is scribbling on the same disk. So each pod in a StatefulSet needs its own storage, private to that pod and tied to its identity.

You already know how a pod claims storage: with a PersistentVolumeClaim, a PVC, which asks the cluster for a volume of a certain size and gets one bound to it. The trouble is that if you wrote a single PVC by hand and pointed every pod at it, all the pods would share one disk. That is the exact disaster you are trying to avoid.

A StatefulSet solves this with a field called volumeClaimTemplates. As the name says, it is a template for a claim. Instead of one shared PVC, the StatefulSet creates a separate PVC for every pod, automatically, one per member. Each pod gets its own private volume, and Kubernetes names each claim after the pod that owns it:

owns

owns

owns

volumeClaimTemplates
name: data
size: 100Mi

pod web-0

PVC data-web-0

pod web-1

PVC data-web-1

pod web-2

PVC data-web-2

The pattern for each PVC name is <template-name>-<statefulset-name>-<ordinal>. So a template named data on a StatefulSet named web produces data-web-0, data-web-1, and so on. Because web-1 always keeps the name web-1, it always reattaches to data-web-1. Its data follows it across restarts, and no other pod ever touches that volume.

In the manifest, volumeClaimTemplates sits alongside the pod template and looks like a small PVC definition - a name, an access mode, and a requested size. Inside the container you mount it at a path with a volumeMounts entry, exactly as you would mount any volume, using the template's name as the volume name.

One thing to know: volumeClaimTemplates is fixed once the StatefulSet is created. You cannot add or resize it by editing the live object. To change the storage you delete the StatefulSet and create it again with the new template, which is why you define the storage up front. In the next task you will build a StatefulSet that comes with per-pod storage from the start.

Commands introduced
kubectl get pvc - list PersistentVolumeClaims, including the per-pod claims a StatefulSet creates

One file, two objects separated by ---: the headless Service cache and the StatefulSet cache whose volumeClaimTemplates entry stamps out one PVC per pod.

bash


cat > /root/cache.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: cache
spec:
  clusterIP: None
  selector:
    app: cache
  ports:
    - port: 80
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: cache
spec:
  serviceName: cache
  replicas: 2
  selector:
    matchLabels:
      app: cache
  template:
    metadata:
      labels:
        app: cache
    spec:
      containers:
        - name: cache
          image: nginx:alpine
          volumeMounts:
            - name: data
              mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 100Mi
EOF
kubectl apply -f /root/cache.yaml
Wait for the pods — each claim binds once its pod is scheduled onto the node.

bash


kubectl rollout status statefulset/cache --timeout=120s
Inspect the claims the template produced.

bash


kubectl get pvc
There are two separate claims, data-cache-0 and data-cache-1, both Bound — template name plus pod name. Each pod owns its private disk; nothing is shared between members.

Ordered, graceful scaling
Lesson
There is one more promise a StatefulSet makes, and it follows naturally from the stable names: pods come and go in a predictable order, never all at once.

When a StatefulSet starts up, it does not launch all its pods together the way a Deployment happily would. It goes strictly in order, lowest number first, and it waits for each pod to be fully ready before starting the next:



  create web-0  ->  wait until Ready  ->  create web-1  ->  wait until Ready  ->  create web-2
Scaling up follows the same rule. Grow a StatefulSet named web from 2 to 3 and it adds exactly one pod, web-2, after web-1 is ready. It never skips a number and never adds two at once.

Scaling down happens in reverse order, highest number first. Shrink web from 3 back to 2 and it removes web-2, leaving web-0 and web-1 untouched:



  scale up:    web-0  web-1        -> add web-2      (next number)
  scale down:  web-0  web-1  web-2 -> remove web-2   (highest first)
Why go to all this trouble? Because stateful apps care deeply about order. In a database cluster the first pod is often the primary and the others join as replicas that copy from it, so the primary must be up before the followers try to connect. Tearing pods down in reverse, highest first, means the lowest-numbered members - usually the most important ones - are the last to go. The app gets a calm, orderly sequence it can depend on instead of a stampede.

Notice what scaling down does not do: it does not delete the PVCs. Remove web-2 and its volume data-web-2 stays behind, so if you scale back up later, web-2 returns and reattaches to the very same data. That is the whole point of stable identity - the data waits for the pod to come home. You scale a StatefulSet with the same kubectl scale command you already know; the StatefulSet just applies it one careful step at a time.

Commands introduced
kubectl scale statefulset <name> --replicas=<n> - change how many pods a StatefulS

-----------------------------------------

scheduling pods on nodes(taints, node selector)

A cluster with more than one node
Lesson
Every cluster you have built so far had exactly one node. That was fine for learning pods, Deployments, Services, and storage - one machine was enough to run everything. But it hid a question you never had to answer: when you create a pod, which node does it run on?

On a one-node cluster the answer is boring - there is only one node, so every pod lands there. The moment a cluster has several nodes, that choice becomes real and interesting. Something has to decide, for each pod, which machine it runs on. This whole topic is about that decision, and about how you can steer it. None of it makes sense on a single node, so the first thing you will do is build a cluster with more than one.

What a multi-node cluster looks like
You will create a cluster with three nodes:


  kind-control-plane      the control-plane node (runs the cluster's brain)
  kind-worker             a worker node (runs your pods)
  kind-worker2            a worker node (runs your pods)
The control-plane node runs the parts of Kubernetes that make decisions - including the scheduler you will meet in the next lesson. By default it does not run your application pods. The two worker nodes are where your pods actually run. So when you deploy an app, its pods will be spread across kind-worker and kind-worker2.

This topic creates its own cluster
Every earlier topic handed you a cluster that was already running. This one is different. Because scheduling only means something with several nodes, you will build the three-node cluster yourself, from a small config file that is already saved on this machine at /root/kind-multinode.yaml.

That file simply tells kind to make one control-plane node and two workers instead of the single node you got from a plain kind create cluster. You point kind at it with the --config flag:


kind create cluster --config /root/kind-multinode.yaml
Everything else about kind is exactly as you learned it back in the first cluster topic - kind starts the nodes as containers, installs Kubernetes, and points kubectl at the new cluster for you. When it finishes, kubectl get nodes will show three nodes instead of one.

One practical note: because building three nodes takes a while, this machine boots with that cluster already created from the same config file. Running the command above therefore reports that a cluster named kind already exists instead of building a second one - exactly the behaviour you saw in the first cluster topic. In the next step you will run it, then confirm all three nodes are Ready.

Commands introduced
kind create cluster --config <file> - cr


How the scheduler decides
Lesson
You now have three nodes. Create a Deployment with a few replicas and its pods will quietly spread across kind-worker and kind-worker2. You never told Kubernetes which node to use, yet each pod ended up somewhere. Who made that call?

The answer is a component called the scheduler. It runs on the control-plane node and its whole job is to answer one question, over and over: this new pod has no node yet - which node should it run on?

The moment a pod is born
When you create a pod (directly, or through a Deployment, or any other controller), it starts life with an empty node assignment. It exists in the cluster, but it is not running anywhere yet - its status is Pending. The scheduler is watching for exactly these unassigned pods. For each one, it works in two steps:

New pod
status Pending

Filter
drop every node the
pod cannot run on

Score
rank the nodes
that survived

Bind
write the chosen node's
name onto the pod

The node's kubelet
runs the pod

First it filters: it removes any node the pod plainly cannot run on - a node without enough free CPU or memory, a node whose taints the pod does not tolerate, a node that does not match the pod's placement rules. Then it scores the nodes that are left and picks the best one. Finally it binds the pod, which just means writing the chosen node's name into the pod. From that point the node's kubelet sees the pod and starts its containers.

By default, any node with room will do
If you give the scheduler no instructions - which is what you have done every time so far - the filter step only removes nodes that genuinely cannot fit the pod. On a healthy cluster with spare capacity, that leaves every worker node as a candidate, and the scheduler simply spreads pods across them. That is why your replicas landed on both workers without you asking.

You can influence the choice
Most of the time the default is exactly what you want, and you leave it alone. But sometimes you need a say - run this pod only on nodes with fast disks, keep these pods off a node reserved for something else. Kubernetes gives you three tools for that, and the rest of this topic is each one in turn: nodeSelector, node affinity, and taints with tolerations.

You can always see where pods actually landed with the wide output of kubectl get pods, which adds a NODE column:



kubectl get pods -o wide
Commands introduced
kubectl get pods -o wide - list pods with extra columns, including the NODE each pod runs on

nodeSelector

Lesson
Here is the first real reason to steer the scheduler. Suppose two of your nodes have ordinary disks and one has a fast SSD, and you have a database pod that should only run on the fast one. Left alone, the scheduler treats the nodes as interchangeable and might put the pod anywhere. You need a way to say "this pod belongs on that kind of node."

The simplest tool for that is nodeSelector. It works in two halves: you put a label on the nodes you care about, then you tell the pod to only run on nodes carrying that label.

Step one - label the node
Labels on nodes work just like the labels you already put on pods - a key=value tag you attach to an object. You add one to a node with:



kubectl label node kind-worker disktype=ssd
That marks the node kind-worker with disktype=ssd. You can confirm it with kubectl get nodes --show-labels, or check one node with kubectl describe node kind-worker.

Step two - ask for it in the pod
Now tell the pod to only land on nodes that carry that label. You do this with a nodeSelector field in the pod's spec:



apiVersion: v1
kind: Pod
metadata:
  name: db
spec:
  nodeSelector:
    disktype: ssd
  containers:
    - name: db
      image: nginx:alpine
When the scheduler filters nodes for this pod, any node without the label disktype=ssd is thrown out. Only kind-worker survives, so that is where the pod runs. The same nodeSelector block works inside a Deployment's pod template too, so every replica gets the same rule.

If nothing matches
This is important: if no node in the cluster carries the label the pod asks for, the filter step removes every node, and the scheduler has nowhere to put the pod. It does not run it anywhere - the pod sits in Pending until a matching node appears. A typo in the label, or forgetting to label the node at all, lands you here. Keep that in mind - you will see this exact failure in the scenario at the end.

Commands introduced
kubectl label node <node> <key>=<value> - add a label to a node

Node affinity
Lesson
nodeSelector is simple, and simple is often all you need. But it can only express one thing: the node must have exactly these labels. It cannot say "prefer SSD nodes but run anywhere if none are free," and it cannot say "any of these three disk types will do." For those richer rules there is node affinity. Think of it as nodeSelector with more expressive language - same idea (match pods to nodes by label), more ways to say it.

Required versus preferred
Node affinity comes in two flavours, and the difference is the whole point:

required - a hard rule. If no node matches, the pod stays Pending, exactly like nodeSelector. The long field name is requiredDuringSchedulingIgnoredDuringExecution.
preferred - a soft wish. The scheduler tries to honour it, but if no node matches it places the pod somewhere else anyway rather than leaving it Pending. The field name is preferredDuringSchedulingIgnoredDuringExecution.
Those long names read worse than they are. The first half says when the rule applies - during scheduling. The second half, IgnoredDuringExecution, just means that once a pod is placed, it will not be moved even if the node's labels change later.

A required rule
Here is a pod that requires a node labeled disktype=ssd - the same result as the nodeSelector you wrote, expressed as affinity:



apiVersion: v1
kind: Pod
metadata:
  name: db
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: disktype
                operator: In
                values:
                  - ssd
Read the matchExpressions line as a sentence: the node's disktype label must be In the list of values [ssd]. The operator is what buys you the extra power - besides In, you can use NotIn to keep a pod off certain nodes, or Exists to match any node that simply has the label regardless of its value. That is more than nodeSelector, which can only test for an exact key=value.

Which should you reach for
Use nodeSelector when a plain exact-match is enough - it is shorter and easier to read. Reach for node affinity when you need a soft preference, a list of acceptable values, or a NotIn-style rule. They solve the same family of problem, so you rarely need both on one pod.

This lesson introduces no new command - you still label nodes with kubectl label node. The rule lives entirely in the pod's manifest.


Taints and tolerations
Lesson
Everything so far has been about attracting a pod to certain nodes - "run here." Sometimes you want the opposite: keep pods away from a node unless they have explicit permission to be there. Maybe a node is reserved for one team's workload, or it has special hardware you do not want random pods using. That is what taints and tolerations are for, and they are worth slowing down on because they work backwards from what you have seen.

A taint repels
A taint is a mark you put on a node that says "keep pods off me." You add one with:



kubectl taint node kind-worker2 dedicated=logging:NoSchedule
That taints the node kind-worker2 with the key dedicated, value logging, and effect NoSchedule. From now on the scheduler will refuse to place any ordinary pod on that node - during its filter step, a tainted node is thrown out. The NoSchedule effect is the common one: it blocks new pods from being scheduled there. (Pods already running on the node are left alone.)

A toleration is permission
A taint by itself would make a node useless - nothing could ever run there. The escape hatch is a toleration: a pod that carries a matching toleration is allowed past the taint. The taint repels; the toleration is the pod's pass to ignore it.

repelled

allowed through

Ordinary pod
no toleration

Node kind-worker2
taint: dedicated=logging:NoSchedule

Pod with a matching toleration
dedicated=logging

You add the toleration to the pod's spec so it matches the taint's key, value, and effect:



apiVersion: v1
kind: Pod
metadata:
  name: logger
spec:
  tolerations:
    - key: dedicated
      operator: Equal
      value: logging
      effect: NoSchedule
  containers:
    - name: logger
      image: nginx:alpine
One thing to be clear about: a toleration only permits a pod to land on a tainted node - it does not send it there. The pod could still be scheduled onto an untainted node instead. If you want to both allow and require a specific node, you pair a toleration with a nodeSelector or node affinity.

You have already met a taint
Remember how your pods never ran on the control-plane node? That is a taint at work. kind automatically taints kind-control-plane with a NoSchedule taint so ordinary workloads stay off it and leave the cluster's brain alone. Your pods simply lacked the toleration for it, so the scheduler kept them on the workers. Now you know the mechanism behind that behaviour.

To remove a taint you added, repeat the command with a trailing - on the key: kubectl taint node kind-worker2 dedicated-.

Commands introduced
kubectl taint node <node> <key>=<value>:<effect> - add a taint that repels pods lacking a matching toleration
kubectl taint node <node> <key>- - remove a taint you added

Why placement matters
Lesson
You now have three tools for steering pods onto nodes - nodeSelector, node affinity, and taints with tolerations. Before the closing scenario, it is worth stepping back to ask when you would actually use them, so they are not just syntax. In real clusters, placement is driven by a handful of recurring needs.

Special hardware. Some nodes have GPUs, fast local SSDs, or more memory than the rest. A machine-learning or database pod should run only where that hardware exists. You label those nodes and use a nodeSelector or node affinity to send the right pods to them, so the expensive hardware is not wasted and the pod is not stranded on a node that cannot serve it.

Dedicated nodes. A team or a sensitive workload sometimes gets its own nodes that nothing else should touch. You taint those nodes so ordinary pods are repelled, then give only the intended pods a matching toleration. That is the "reserve this node" pattern, and it is exactly how kind keeps your pods off the control-plane node by default.

Keeping the control-plane clear. The control-plane node runs the cluster's brain. You generally do not want application pods competing with it for CPU and memory, which is why it comes tainted. If you ever do need something there (rare), a toleration is how you would allow it.

Spreading for resilience. Sometimes the goal is the opposite of pinning - you want copies of an app spread across different nodes so that losing one node does not take the whole app down. The default scheduler already spreads replicas somewhat, and richer spreading rules exist for when you need to guarantee it.

The through-line is simple: the scheduler's default of "any node with room" is right most of the time, and you should leave it alone when it is. Reach for these tools only when a real requirement - hardware, isolation, or resilience - forces a pod onto, or away from, particular nodes. Used sparingly they are powerful; used everywhere they make a cluster rigid and hard to reason about.

In the final step you will diagnose what happens when one of these rules is set wrong and a pod cannot be placed at all.
---------------------------------------------



Ingress and the ingress controller


Lesson
Here is the part that surprises people. An Ingress object, on its own, does nothing.

An Ingress is just a list of routing rules written down as a Kubernetes object: send /shop to the shop Service, send blog.example.com to the blog Service, and so on. You can create one, kubectl get it, and see it sitting there perfectly happy. And yet no traffic will be routed, because an Ingress is only a description of what you want. It is a sign on the wall. It does not move anything.

The thing that actually reads those rules and forwards live traffic is a separate piece of software called an ingress controller. It runs as pods inside the cluster, usually a real web proxy such as NGINX. It watches for Ingress objects, turns their rules into its own proxy configuration, and then sits at the edge accepting requests and passing each one on to the right Service.

reads your
Ingress rules

request

ingress controller
NGINX running as
pods in the cluster

matching Service

So there are two separate things, and you need both:

The Ingress object - the rules you write. One per app or group of apps.
The ingress controller - the running software that enforces every Ingress object in the cluster. You install it once.
This split is why a brand new cluster ignores your Ingress completely. Deployments and Services work out of the box because the parts that run them are always present in the cluster. An ingress controller is not built in. If you never install one, you can create all the Ingress objects you like and nothing will ever answer. That single fact is behind most "my Ingress does not work" confusion, so hold on to it.

There are several ingress controllers to choose from. A very common one, and the one this topic uses, is ingress-nginx - an NGINX based controller maintained by the Kubernetes project. The next lesson installs it into your cluster.


Installing ingress-nginx
Lesson
The ingress-nginx project ships a ready made manifest that creates everything the controller needs - its namespace, its Deployment, its Service, and the permissions it uses. You install it by applying that one file, the same kubectl apply -f you already use, except the -f points at a URL instead of a local file.

There is one wrinkle to handle first, and it comes from running Kubernetes inside Docker with kind.

Prepare the node
The kind flavour of the ingress-nginx manifest asks to run its controller pod only on a node that carries the label ingress-ready=true. A plain kind cluster does not have that label, so without it the controller pod would sit in Pending forever, unable to schedule. You add the label yourself. First find the node's name:



kubectl get nodes
Then label that node (swap in the name you saw):



kubectl label node <node-name> ingress-ready=true
Labelling nodes and how scheduling uses labels is exactly what you covered in the scheduling topic - this is the same idea, telling the scheduler where a pod is allowed to land.

Apply the manifest
Now install the controller by applying the official kind manifest:



kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
This creates a namespace called ingress-nginx with the controller and its Service inside it.

Wait until the controller is ready
The controller pod takes a little while to pull its image and start. Do not move on until it reports Ready. Instead of watching kubectl get pods by hand, ask Kubernetes to block until the condition is met:



kubectl wait --namespace ingress-nginx --for=condition=Ready pod --selector=app.kubernetes.io/component=controller --timeout=180s
kubectl wait watches the matching pods and returns only once they reach the condition you named, or gives up after the timeout. When this command returns success, your ingress controller is running and every Ingress you create from now on will actually be enforced.

Commands introduced
kubectl label node NAME ingress-ready=true - add the label the kind ingress controller needs to schedule
kubectl apply -f URL - apply a manifest served from a URL, here the ingress-nginx installer
kubectl wait --for=condition=Ready pod ... - block until the matching pods are Ready

Path-based routing
Lesson
The most common thing you want from an Ingress is to serve several apps under one address, told apart by the path in the URL. Everything under /app1 goes to one Service, everything under /app2 goes to another. This is called path-based routing.

To see it clearly you need two tiny apps that answer with different text. A perfect fit is hashicorp/http-echo, a very small image whose only job is to reply with whatever text you pass it. Here is the first app as a Deployment plus a ClusterIP Service, both named app1:



apiVersion: apps/v1
kind: Deployment
metadata:
  name: app1
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app1
  template:
    metadata:
      labels:
        app: app1
    spec:
      containers:
        - name: app1
          image: hashicorp/http-echo:latest
          args:
            - "-text=app1"
          ports:
            - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: app1
spec:
  selector:
    app: app1
  ports:
    - port: 80
      targetPort: 5678
The args line is how you pass a flag to the container, the same way you passed arguments after docker run image. Here -text=app1 tells http-echo to reply with the word app1. The app listens on port 5678, so the Service forwards its port 80 to targetPort: 5678. A second app named app2 is identical with app1 swapped for app2 throughout, and -text=app2.

With both Services in place, one Ingress routes by path:



apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: apps
spec:
  ingressClassName: nginx
  rules:
    - http:
        paths:
          - path: /app1
            pathType: Prefix
            backend:
              service:
                name: app1
                port:
                  number: 80
          - path: /app2
            pathType: Prefix
            backend:
              service:
                name: app2
                port:
                  number: 80
Read the rule top to bottom. ingressClassName: nginx says "let the ingress-nginx controller handle this." Under paths, each entry maps a path to a backend Service and port. pathType: Prefix means "match this path and anything under it." So a request for /app1 is forwarded to the app1 Service on port 80, and /app2 to the app2 Service. One address, two apps, split by path.

You inspect an Ingress just like any other object:



kubectl get ingress


kubectl describe ingress apps
describe is the useful one - it prints each host, each path, and the backend Service behind it, so you can confirm the rules are what you meant.

Commands introduced
kubectl get ingress - list the Ingress objects in the cluster
kubectl describe ingress NAME - show an Ingress rules, paths, and backends

cat > /root/apps.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app1
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app1
  template:
    metadata:
      labels:
        app: app1
    spec:
      containers:
        - name: app1
          image: hashicorp/http-echo:latest
          args: ["-text=app1"]
          ports:
            - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: app1
spec:
  selector:
    app: app1
  ports:
    - port: 80
      targetPort: 5678
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app2
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app2
  template:
    metadata:
      labels:
        app: app2
    spec:
      containers:
        - name: app2
          image: hashicorp/http-echo:latest
          args: ["-text=app2"]
          ports:
            - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: app2
spec:
  selector:
    app: app2
  ports:
    - port: 80
      targetPort: 5678
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: apps
spec:
  ingressClassName: nginx
  rules:
    - http:
        paths:
          - path: /app1
            pathType: Prefix
            backend:
              service:
                name: app1
                port:
                  number: 80
          - path: /app2
            pathType: Prefix
            backend:
              service:
                name: app2
                port:
                  number: 80
EOF


Host-based routing
Lesson
Path routing is great when your apps live under one address at different paths. But often each app has its own name: shop.example.com and blog.example.com, or in a lab app1.example.com and app2.example.com. You want the Ingress to look at which host the browser asked for and send it to the matching Service. This is host-based routing.

Every HTTP request carries the host name it was meant for, in a header called Host. Your browser fills it in from the address bar. An Ingress can branch on that header, giving each host its own rule:



apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: sites
spec:
  ingressClassName: nginx
  rules:
    - host: app1.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: app1
                port:
                  number: 80
    - host: app2.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: app2
                port:
                  number: 80
The shape is the same as before, with one addition: each rule now has a host field. A request for app1.example.com matches the first rule and goes to the app1 Service; a request for app2.example.com matches the second and goes to app2. The path is just / here because the host alone decides where traffic lands.

There is a practical detail on a lab cluster. Names like app1.example.com are not real, so there is no DNS pointing them anywhere. On a real cluster you would create a DNS record for each host pointing at the ingress controller. To test the routing without real DNS, you send the request to the controller directly and set the Host header by hand, so the controller still sees Host: app1.example.com and applies the matching rule. The routing logic is identical to production - only the way the request finds the controller differs.


------------------------------------------------

Auto scaling

Installing metrics-server
Lesson
Autoscaling needs live numbers: how much CPU and memory each Pod is actually using right now. Something has to collect those numbers and hand them to Kubernetes. That something is a small add-on called metrics-server.

metrics-server runs as a Pod in the cluster. It quietly asks every node how busy each Pod is, gathers up the CPU and memory readings, and makes them available through the Kubernetes API. Once it is running, commands and autoscalers can ask "how hot is this app?" and get a real answer. It is not installed on a fresh cluster, so you add it yourself. You only do this once.

You install it the same way you installed ingress-nginx a couple of topics back: by applying a manifest the project publishes. It is one command:



kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
That creates a Deployment named metrics-server in the kube-system namespace, along with the permissions it needs. So far this is nothing new

it is just apply, pointed at a file on the internet.
The kind detail you must not skip
There is one wrinkle that is specific to running Kubernetes inside kind (which is what your practice cluster is). metrics-server talks to each node over a secure connection and, by default, insists on verifying that node's TLS certificate. In a kind cluster those certificates are not set up the way metrics-server expects, so it refuses to trust the nodes and never manages to collect anything. Left alone, it starts but stays stuck, reporting no data forever.

The fix is to tell metrics-server, on this cluster only, to skip that certificate check. You do that by adding one extra startup flag, --kubelet-insecure-tls, to its container. Rather than editing the manifest by hand, you patch the running Deployment to append the flag:



kubectl -n kube-system patch deployment metrics-server --type=json -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
That patch adds --kubelet-insecure-tls to the end of the container's argument list, which makes metrics-server stop verifying node certificates. Kubernetes then rolls out a new metrics-server Pod with the flag applied. This is a kind and lab convenience - on a real production cluster you would fix the certificates properly instead of skipping the check - but for learning it is exactly what you need.

After the patch, give it a moment. metrics-server has to restart with the new flag, become Available, and then take its first readings before any usage numbers appear. That can take thirty to sixty seconds. You can watch it come up with the kubectl get deployment you already know:



kubectl get deployment metrics-server -n kube-system
When its READY column reads 1/1, metrics-server is up and collecting.

Commands introduced
kubectl apply -f <metrics-server components url> - install the metrics-server add-on into the cluster
kubectl -n kube-system patch deployment metrics-server --type=json -p ...
append the --kubelet-insecure-tls flag so metrics-server works on kind

Reading usage with kubectl top
Lesson
Now that metrics-server is collecting numbers, you can read them. Up to now kubectl get has told you what exists and whether it is running, but never how hard it is working. A Pod can show Running while it sits idle or while it is pinned at full CPU - get looks the same either way. To see effort, not just status, there is a different command: kubectl top.

kubectl top reports live CPU and memory usage. It comes in two forms. The first shows you the nodes:



kubectl top nodes


NAME                 CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
kind-control-plane   243m         6%     1120Mi          58%
Read that line across. The node is using 243m of CPU, which is about six percent of its total, and 1120Mi of memory, about fifty-eight percent. Those are the same units from the resources topic: m for millicores of CPU and Mi for mebibytes of memory. Now they are measured usage, not the requests and limits you wrote down - this is what the node is really doing this second.

The second form shows you the Pods:



kubectl top pods


NAME                        CPU(cores)   MEMORY(bytes)
web-auto-6c9d8f7b4-abcde    2m           12Mi
web-auto-6c9d8f7b4-fghij    1m           11Mi
Each row is one Pod and how much CPU and memory it is burning right now. A quiet nginx Pod barely registers, a couple of millicores. Put it under a flood of requests and that number climbs. This per-Pod view is exactly the signal an autoscaler watches: when the CPU on these Pods rises, that is the cue to add more of them.

One thing to expect. If you run kubectl top in the first minute after installing metrics-server, you may see an error like "metrics not available yet." That is not broken - metrics-server simply has not taken its first readings. Wait half a minute and try again, and the numbers appear. If they never appear at all, that is the sign metrics-server is not healthy, which is the trail you will follow in this topic's final scenario.

Commands introduced
kubectl top nodes - show live CPU and memory usage per node
kubectl top pods - show live CPU and memory usage per Pod

What a HorizontalPodAutoscaler is
Lesson
You have the measurement in place. Now for the thing that acts on it. The object that does autoscaling in Kubernetes is called a HorizontalPodAutoscaler, almost always shortened to HPA. The "horizontal" part means it scales by changing the number of Pods (adding and removing copies), which is the kind of scaling you already know, as opposed to making a single Pod bigger.

An HPA is a small rule you attach to a Deployment. You give it three things: the lowest number of replicas you will tolerate, the highest, and a target for how busy the Pods should be. A typical one reads: keep this Deployment between 1 and 5 replicas, aiming for about 50 percent CPU. Once it exists, the HPA does the watching for you. Every few seconds it checks the average CPU across the Pods, compares it to your target, and adjusts the replica count to close the gap.

20% - Pods are bored

50% - right on target

90% - Pods are slammed

HPA rule
min 1, max 5, target 50% CPU

average CPU vs target

scale down toward min

hold steady

scale up toward max

change the number of Pod copies

Follow the logic. If the Pods are averaging 90 percent CPU and your target is 50, they are working nearly twice as hard as you want, so the HPA adds Pods to spread the load until the average settles back down. If they drop to 20 percent, they are barely working, so it removes Pods to stop wasting capacity - but never below your minimum, and never above your maximum. The min and max are your guardrails: they stop the autoscaler from scaling to zero on a quiet night or ballooning without limit on a bad day.

An HPA needs CPU requests to work
Here is the requirement that trips people up, so read it twice. An HPA that targets CPU can only work if the Pods it watches have a CPU request set. This connects straight back to the resources topic. Your target is "50 percent CPU" - but 50 percent of what? The answer is 50 percent of the Pod's CPU request. The request is the baseline the percentage is measured against. A Pod requesting 200m and using 100m is at 50 percent. With no request set there is no baseline, so the HPA has nothing to take a percentage of, and it simply cannot compute utilization.

So the Deployment you point an HPA at must have a resources.requests.cpu on its container, exactly as you set in the resources topic. Miss it, and the HPA will sit there showing its target as <unknown> and never scale. That failure, and its twin where metrics-server is missing, are the subject of the final scenario.

Creating an HPA
The quick way to create one is a single command, kubectl autoscale, which builds the HPA object for you from a Deployment:



kubectl autoscale deployment web-auto --cpu-percent=50 --min=1 --max=5
Read left to right: autoscale the Deployment named web-auto, aim for 50 percent CPU, and keep it between 1 and 5 replicas. That creates an HPA named web-auto pointed at that Deployment. You can list HPAs with kubectl get hpa, just like any other resource.

Commands introduced
kubectl autoscale deployment <name> --cpu-percent=<n> --min=<n> --max=<n>
create an HPA that scales a Deployment on average CPU
kubectl get hpa - list HorizontalPodAutoscalers and their current targets

