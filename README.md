<p align="center"><img src="assets/banner.svg" alt="Terraform + Ansible: The Handoff" width="100%"></p>

| | |
|-|-|
| **Time** | 105-120 min |
| **Cost** | a few cents (destroy it when you finish) |
| **You need** | An AWS administrator user, the AWS CLI v2, Terraform 1.10 or newer, Ansible (ansible-core 2.15 or newer, with the amazon.aws collection and boto3), git, curl and a terminal (Linux, macOS, or Windows with WSL) |

> [!TIP]
> **Read this the day before:** [`before.pdf`](before.pdf) is one page with the problem, the steps, the key ideas and the traps of this lab. It takes five minutes.

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission. A word in angle brackets in a command, like `<handle>` or `<id>`, is a placeholder: replace it, brackets included, with your own value.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

**In short:** Terraform builds two servers; Ansible configures them. You connect the two so that no human ever copies an IP address between them: Terraform tags the servers, Ansible finds them by tag. Then you destroy one server and get everything back with two commands.

| You start with | You finish with |
|----------------|-----------------|
| the network (provided), and starters with one worked example each: the key pair and the web firewall in Terraform, the inventory's basics, the baseline play, one template | two servers built by one Terraform resource, a dynamic inventory with no IP in it, a playbook that configures both, Nginx that finds the app server by itself, and a green `verify.sh` |

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=3c626cca" width="300" alt="A server replaced and found again by tag instead of by address"></p>

Last time, Ansible's list of servers was a text file with two IP addresses pasted by hand. A server was replaced, its IP changed, nobody updated the file, and Nginx spent a day sending traffic to a machine that no longer existed. Pollie's site needs two servers: a **web** server for the public and an **app** server that only the web server may talk to.

> [!IMPORTANT]
> **Your mission**
> - Complete the Terraform: the app firewall and **both servers from one resource** (the network, the key pair and the web firewall are provided)
> - Complete a **dynamic inventory** that finds the servers in AWS by tag, with no IP address in any file
> - Complete one playbook that configures both: a baseline (done), a tiny status service on the app server, Nginx on the web server
> - Make Nginx learn the app server's private IP **from the inventory**, not from you
> - Replace the app server and see everything heal without editing a file

**Time:** 105-120 min | **Cost:** free tier, a few cents | **You need:** an AWS administrator user, the AWS CLI v2, Terraform 1.10 or newer, Ansible (`ansible-core` 2.15 or newer) with the `amazon.aws` collection and `boto3`, git, curl and a terminal. On Windows use WSL. Everything uses `us-east-1`.

> [!NOTE]
> **Note** You share one AWS account with your whole class, so every resource this lab creates carries a `student` tag with your **handle**: your IAM user name in lowercase (`.lab/handle.sh` prints it). The provided `data "external"` block in `terraform/main.tf` adds the tag for you, so leave it alone. The checks and the teardown proof only look at resources with your handle, and never touch your classmates'.


<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - Prepare your machine

Fork this repository, clone your fork, and run:

```bash
./setup.sh
```

Run it **without** `sudo`.

It checks your tools, clones Pollie's web app into `pollie/`, creates an SSH key in `keys/` and writes your public IP into `terraform/terraform.tfvars` (not committed). **It creates nothing in AWS.**

If it complains about `boto3`: the dynamic inventory plugin runs inside Ansible's own Python, and that Python needs `boto3`. The message tells you the exact command for your installation.

Now read what is provided:

1. `terraform/main.tf` is the work of the "network team": a VPC, an internet gateway, one public subnet and the Ubuntu image to use. Read it. Do not change it.
2. `files/pollie_status.py` and `files/pollie-status.service` are a very small service (a Python script and its systemd unit) that will run on the app server and answer on port 8000.

> [!NOTE]
> **Think** The app server will have a public IP too (it needs one to reach the internet for `apt` and for you to reach it by SSH). Yet nobody on the internet may reach port 8000 on it. Which resource decides that? Hold that thought for Part 1.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - Terraform: the servers

<p align="center"><img src="assets/gifs/recon.gif?v=cd5178a6" width="640" alt="Terminal recording: the generated SSH key and Terraform files, and verify.sh failing because the two servers do not exist yet"></p>

Open `terraform/servers.tf` with `nano terraform/servers.tf` (`Ctrl+O`, `Enter` saves, `Ctrl+X` closes). The key pair and the web server's security group are **written for you as an example**. Read them, then do the three `TODO`s:

1. The **app server's security group**: SSH from your address only (`var.my_ip_cidr`), and port 8000 **only from the web server's security group**: a rule that points at a group, not at an address.
2. **One** `aws_instance` resource that builds *both* servers (`for_each` over a small map). The comment gives you the map; the settings are Ubuntu from the provided image parameter, `t3.micro`, IMDSv2 required, tags `Name = pollie-<role>` and `Role = <role>`.
3. Two outputs: `web_url` and `ssh_hint`.

Run it:

```bash
cd terraform
terraform init
terraform apply
```

> [!NOTE]
> **Think** You tagged the servers `Role`. Terraform will never read that tag again. Who will? Write your guess down; Part 2 shows the answer.

> [!NOTE]
> **Predict** In ten minutes you will replace the app server. It will get a new instance ID, a new public IP and a new private IP. Which of those will still be right in the security group rule? Answer before you check.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 - The inventory that has no addresses

Ansible needs a list of machines. A static `inventory.ini` would hold two IPs that go stale. Instead use the **`amazon.aws.aws_ec2` inventory plugin**: it asks AWS "which instances exist?" every time you run Ansible.

`ansible.cfg` is **done for you**: read its comments, nothing to change. In `inventory.aws_ec2.yml` the plugin, the region, the host names and the address to connect to are done; open it with `nano inventory.aws_ec2.yml` and add the two `TODO` sections (the filters and the groups). The inventory must only find **your** servers: filter on your handle as well as on the lab tag (`.lab/handle.sh` prints it). Then look at what Ansible sees:

```bash
ansible-inventory --graph
ansible-inventory --host pollie-web
```

You want the groups `role_web` and `role_app`, built from the `Role` tag, and the host names from the `Name` tag. Read the variables of one host: find the one that holds its **private** IP address. You will need it in Part 4.

```bash
ansible all -m ping
```

Servers take about a minute to accept SSH after they start. If `ping` says `UNREACHABLE`, wait and try again; if it still fails after three minutes, check the security group, the key and `ansible.cfg`.

> [!NOTE]
> **Think** The plugin filters on `tag:lab`. What would happen if this account also had your colleague's servers from another exercise, and the filter was missing?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - The playbook

Open `site.yml` with `nano site.yml`. **Play 1** (the baseline for every server) is written for you as an example: read how each task uses one module. Write **play 2** (`role_app`) and **play 3** (`role_web`) as described in the comments below it; most tasks use the same modules as play 1. Rules: **modules only** (no `shell`, `command`, `raw`, `script`) and **running it twice must change nothing**.

```bash
ansible-playbook site.yml
ansible-playbook site.yml
```

Read both recaps. The second one must say `changed=0` for both servers.

> [!TIP]
> **Stuck?** The systemd unit file is new, so `systemd` must be told to reload before it can start the service: put `daemon_reload` in a handler, and look up `meta: flush_handlers` to run it *before* the task that starts the service. Nginx answers `502` after you configured the proxy: the app service is not running, or port 8000 is closed to the web server's group. Nginx refuses the config: run `sudo nginx -t` on the server and read the line number.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 4 - The value that crosses the boundary

Two templates:

- `templates/status.json.j2` is **done**, as the example of a template: it writes the app server's **own name and private IP** into a small JSON document that the status service serves.
- `templates/pollie.conf.j2` is Nginx's site, also written, except for one word: `APP_PRIVATE_IP` in the `proxy_pass` line. That is your job.

The second one needs the private IP of a **different** host from the one it is being rendered for. In Ansible, every host's variables are reachable through `hostvars`, and `groups` lists which hosts are in which group. Replace `APP_PRIVATE_IP` with an expression built from those (the comment in the file shows the three pieces). No IP address may be typed anywhere.

```bash
ansible-playbook site.yml
curl -i http://<web ip>/
curl http://<web ip>/api/status
```

The first shows Pollie's page and your `X-Served-By` header. The second travels: your laptop, Nginx on the web server, the private network, the Python service on the app server. The JSON that comes back must contain the app server's private IP.

> [!NOTE]
> **Think** Try `curl http://<app public ip>:8000/status` from your laptop. What happens, and which of your Terraform lines is responsible?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 5 - Destroy a server. Heal it.

This is the whole point of the lab. Replace the app server only:

```bash
cd terraform
terraform apply -replace='aws_instance.server["app"]'
cd ..
ansible-inventory --graph
```

The new server has a new IP and no software. Wait for SSH, then:

```bash
ansible-playbook site.yml
curl http://<web ip>/api/status
```

Look at the recap: which server had many changes (about 9 or 10, depending on your handlers) and which only `changed=2`? Why did the web server change at all, if you did not touch it?

Did you edit a single file between the replacement and the working site? If the answer is no, you have built what this lab is about.

> [!NOTE]
> **Predict** You add a *third* server by changing one number in Terraform. What would you have to change in Ansible for it to be configured too? What if it has a new `Role` tag?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 6 - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=097d17f6" width="640" alt="Terminal recording: verify.sh replacing the app server, re-running Ansible and checking the web site, the API and the closed port 8000, ending with ALL CHECKS PASSED 31 of 31"></p>

```bash
./verify.sh
```

It checks your code, reads the **real servers and firewalls** in AWS, runs `terraform plan` (it must find nothing to change), asks the inventory what it sees, **runs your playbook twice** (the second run must change nothing) and uses the site, including the proof that the private IP in the JSON is the real one and that port 8000 is closed to the internet. It takes a few minutes. Fix what is red and run it again until it ends with **ALL CHECKS PASSED**.

> [!TIP]
> **Stuck?** `The amazon.aws.aws_ec2 plugin ... boto3`: install it in Ansible's Python (see Part 0). Inventory is empty: the filter has the wrong tag, or the servers are not `running` yet. `Permission denied (publickey)`: `ansible.cfg` has the wrong key path or user (`ubuntu` on this image). `UNREACHABLE` after your IP changed: update `terraform/terraform.tfvars` and run `terraform apply`; the SSH rule is a /32 on purpose.

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=99046ec3" width="640" alt="Terminal recording: teardown.sh destroying 16 resources, then verify-teardown.sh ending with TEARDOWN VERIFIED 7 of 7"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `./teardown.sh` (it runs `terraform destroy`, then removes the generated SSH key and the cloned Pollie source). Everything is tagged `lab=terraform-ansible-handoff`.

Then run the proof:

```bash
./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `terraform/servers.tf`: key pair, security groups, the two servers and the outputs (the network in `main.tf` is provided)
- `inventory.aws_ec2.yml`: the dynamic inventory
- `site.yml` (plays 2 and 3) and `templates/pollie.conf.j2`

**Questions to answer**

1. The Nginx template needs the private IP of the app server. Paste the line and say where that value comes from (Terraform, AWS, Ansible?) and what happens to it when the app server is rebuilt.
2. Replace the app server (`terraform apply -replace=...`), run the playbook again and `curl` the web server's `/api/status`. Paste both. What did you have to edit by hand? If the answer is "nothing", which two design choices made that true?
3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.
4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->
