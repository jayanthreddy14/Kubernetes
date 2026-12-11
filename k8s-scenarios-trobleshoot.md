1. ImagePullBackOff - the image will not pull
Lesson
Here is the most common failure a beginner hits. You deploy something, run kubectl get pods, and instead of Running you see this:



NAME                    READY   STATUS             RESTARTS   AGE
web-7c9b6d5f4-abcde     0/1     ImagePullBackOff   0          30s
ImagePullBackOff means Kubernetes could not download the container image. Before a container can start, the node has to pull its image from a registry. If that pull fails, there is no image to run, so the pod is stuck at 0/1 ready. BackOff is Kubernetes saying it tried, failed, and is now waiting a bit longer before trying again - the gaps between retries grow so it does not hammer the registry. You may briefly see ErrImagePull too; that is the first failed attempt, and ImagePullBackOff is what it settles into.

Why does the pull fail?
Almost always one of these:

A typo in the image name or tag. nginx:alpne instead of nginx:alpine. This is by far the most common cause.
The tag does not exist. The repository is real but there is no image with that tag, for example nginx:99.99.
The image is private and the cluster has no credentials to pull it.
Diagnosing it with the loop
get already told you the status. Now run step two:



kubectl describe pod web-7c9b6d5f4-abcde
Scroll to the Events section and you will see the reason spelled out, something like:



Warning  Failed  Failed to pull image "nginx:alpne":
                 ... not found
There is your answer. Kubernetes is not being mysterious - it tells you the exact image string it tried to pull and that it could not be found. Notice you never needed kubectl logs here. The container never started, so there are no application logs to read. This failure lives entirely in the Events, which is why describe is the right second step.

Fixing it
The fix is to point the workload at a correct, reachable image. For a Deployment you change the image and Kubernetes rolls out a new pod with the right one, using the same rolling update you saw earlier. Once the good image pulls, the pod moves to Running and 1/1 ready.

ex:

Reproduce the mistake first — the tag has a deliberate typo.

bash


kubectl create deployment web-fix --image=nginx:alpne
Diagnose it with the loop: the pod sits at ImagePullBackOff, and the Events name the exact image string that failed to pull.

bash


kubectl get pods -l app=web-fix
kubectl describe pod -l app=web-fix | tail -n 8
Fix the deployment by pointing its container at the real image — the *= form updates the container without needing its name — and wait for the rollout to replace the broken pod.

bash


kubectl set image deployment/web-fix '*=nginx:alpine'
kubectl rollout status deployment/web-fix --timeout=120s
Confirm the repair.

bash


kubectl get deploy web-fix
READY reads 1/1: with a pullable image the new pod started, and the Events that diagnosed the failure are the same ones that now record the successful pull.

--------------------------------------

2.CrashLoopBackOff - the container keeps dying
Lesson
This time the image pulls fine, but you still do not get a healthy pod:



NAME                 READY   STATUS             RESTARTS   AGE
worker-abcde         0/1     CrashLoopBackOff   5          2m
CrashLoopBackOff means the container starts, then exits, and Kubernetes keeps restarting it, and it keeps exiting - a loop. The giveaway is the RESTARTS column: it climbs and climbs. Kubernetes restarts a crashed container automatically (that is a good thing), but if the program dies every time, all that restarting achieves is a loop. As with image pulls, BackOff means it waits longer between each attempt so it is not restarting the thing hundreds of times a second.

Container starts

Program exits / crashes

BackOff: Kubernetes waits
longer before trying again

Kubernetes restarts
the container

Why does the container keep exiting?
This is different from ImagePullBackOff in an important way. There, nothing ever ran. Here, the container did run - the problem is inside the application. Common causes:

The command finishes immediately. The container ran a command that exits right away (a script with nothing to keep it alive), so from Kubernetes' view it "stopped" and gets restarted. A container only stays up as long as its main process stays up.
The app crashes on startup - a missing environment variable, a config file it cannot find, a database it cannot reach, so it prints an error and exits non-zero.
A failing liveness probe keeps killing a container that is actually alive, which you saw in the health probes topic.
Diagnosing it with the loop
describe will confirm the state and show the restart count and the last exit code in the Events, but for a crash the real answer is usually in the application's own output. So this failure is the one where you reach step three of the loop:



kubectl logs worker-abcde
The logs show whatever the program printed just before it died - the stack trace, the "config not found" line, the missing variable. That message is the crash's cause.

There is a catch. By the time you look, the crashed container has already been replaced by a fresh one that has not printed the error yet. To read the output of the previous, dead container, add a flag:



kubectl logs worker-abcde --previous
--previous shows the logs from the last container before the current restart - often the only place the real error still exists.

Fixing it
Fix the reason the process exits. If the command finishes too soon, give it a long-running command. If it is missing config, supply the ConfigMap or Secret. Once the process stays up, restarts stop climbing and the pod settles at Running and 1/1.

Next you will fix a pod that crashes because its command exits immediately.

Commands introduced
kubectl logs <pod> --previous - show the logs of the previous, crashed container

-------------------------------------------

3.Pending - the pod cannot be scheduled
Lesson
The third common failure looks different from the other two, because the container never even gets a chance to run:



NAME                READY   STATUS    RESTARTS   AGE
big-7d5c8-abcde     0/1     Pending   0          1m
A pod in Pending has been accepted by the cluster but has not been placed on a node yet. For a second or two at startup that is normal - it is waiting to be scheduled or the image is downloading. But a pod that sits at Pending and never moves is telling you something more serious: Kubernetes cannot find a node that will take it.

Remember how scheduling works. When you create a pod, the scheduler looks at every node and picks one with enough room and no rule against it. If no node qualifies, the pod has nowhere to go, so it waits at Pending indefinitely.

Why can no node take it?
The usual reasons, all about the pod not fitting:

The resource request is too big. If the pod requests more memory or CPU than any node has free, no node can satisfy it. Asking for 64Gi of memory on a small cluster is a guaranteed Pending. You met resource requests in the resources topic.
A nodeSelector matches nothing. If the pod insists on a node label that no node carries, the scheduler has no candidate.
Every node is tainted against the pod, so none will accept it.
Diagnosing it with the loop
This failure lives entirely in scheduling, which is Kubernetes' job, so the answer is in the Events again - not the logs (there is no container yet to log anything). Run describe:



kubectl describe pod big-7d5c8-abcde
and read the Events for a FailedScheduling warning that states the reason outright, for example:



Warning  FailedScheduling  0/1 nodes are available:
                           1 Insufficient memory.
That line tells you both the problem (insufficient memory) and the scale of it (0 of 1 nodes could fit the pod). No guesswork.

Fixing it
Make the pod fit. If it asked for more resources than exist, lower the request to something the node can spare. If a nodeSelector points at a label no node has, correct the label. Once the pod fits a node, the scheduler places it, and it moves out of Pending into Running.

Next you will fix a workload stuck Pending because it asked for impossible resources.

-------------------------------

4. Live debugging with exec and logs


Lesson
Sometimes the status is Running and the Events are clean, but the app still is not behaving. The overview cannot help here - you need to get closer to the running container itself. Two tools you already have do exactly that.

Get a shell inside the pod with exec
When you want to poke around inside a running container - check a file, test a connection, look at an environment variable - open a shell in it, just as you did with docker exec:



kubectl exec -it web -- sh
Now you are at a prompt inside the container. From here you can confirm the things the app depends on are really there: is the config file at the path it expects, is the environment variable actually set, can this pod reach another service. This turns "it should work" into "I checked, and here is what is actually true inside the pod." Type exit to leave.

Read the app's output with logs
Logs remain your window into what the program itself is saying:



kubectl logs web
And when a container has crashed and restarted, remember the flag from the CrashLoopBackOff lesson - kubectl logs web --previous shows the output of the dead container, which is often where the real error was printed.

How exec and logs divide the work
The two answer different questions. logs tells you what the app said - its own account of what happened. exec lets you check what is true - the actual state of files, variables, and connections inside the container, right now. When logs are not enough, exec in and look for yourself. Between them they cover almost everything happening inside a pod that is up but misbehaving.

Both of these are read-and-inspect tools - reach for them after the loop has narrowed the problem to one running pod. Next you will meet one more way to test a pod directly.

Commands introduced
kubectl exec -it <pod> -- sh - open an interactive shell inside a running pod

--------------------------------------------

5. Test a pod directly with port-forward


Lesson
Here is a debugging question that comes up constantly: a page will not load, and you cannot tell whether the app is broken or the networking in front of it is broken. Is nginx itself down, or is the Service pointing at the wrong pods? Guessing wastes time. You want to talk to the pod directly, cutting the Service and everything else out of the picture.

That is what port-forward does, and you have met it before:



kubectl port-forward pod/web 8080:80
This opens a private tunnel from a port on your machine (8080) straight to a port inside that one pod (80), bypassing Services entirely. While it runs, anything you send to localhost:8080 lands directly on the pod. In another terminal:



curl localhost:8080
Now the result tells you exactly where the fault is:

You get the page. The pod and its app are fine. The problem is in the layer you skipped - the Service, its selector, or its endpoints. Go check that the Service actually matches this pod's labels.
You get nothing, or an error. The app inside the pod is the problem, not the networking. Go back to kubectl logs and kubectl exec on this pod.
You can point port-forward at a Service too, but during debugging the pod form is the more useful one, precisely because it isolates a single pod and removes every other moving part. It is the tool for splitting one big "the site is down" into the smaller, answerable "is it the app or the wiring?"

Press Ctrl+C to close the tunnel when you are done - port-forward only works while the command is running, so it is a debugging aid, never how you expose an app for real. For that you have Services.

You now have the whole toolkit: get to spot it, describe and kubectl get events to read what Kubernetes did, logs for the app's own words, exec to look inside, and port-forward to isolate app from network. Next, a scenario to practise reaching for the right one first.

Commands introduced
kubectl port-forward pod/<name> <local>:<pod> - tunnel a local port straight to one pod, bypassing Services