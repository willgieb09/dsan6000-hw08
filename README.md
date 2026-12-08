# DSAN 6000 Homework 8: Distributed Machine Learning with Spark MLlib


> \[!WARNING\] If you have cloned the repository **template** from the
> `https://github.com/jpowerj/dsan6000-hw08` URL, you are **not starting
> the assignment correctly!** That is, if the command you used to clone
> the repo onto EC2 looks like:
>
> `git clone https://github.com/jpowerj/dsan6000-hw08`
>
> This will **not work** for assignments in this course, since you
> **will not be able to push your changes** back to this repository!
> (Notice how the above code purposefully has *no copy button!*)
> Instead, you need to create your **own *private* version of the
> template** (shared with instructors only), as described in the next
> section.

### Creating Your Own *Private* Repo From the Template

Click the **green “Use this template” button** in the upper-right corner
of the template repo on GitHub, then choose the “Create a new
repository” option. On the next page, you will be able to create a **new
repository** in **your own GitHub account**. Follow these steps to set
up your new private repository:

1.  Within the **“1. General”** section, call it **`dsan6000-hw08`**
    (the same name as the template), and
2.  Within the **“2. Configuration”** section, choose **Private**
3.  Click the green **Create Repository** button
4.  Once the repository has been created, open the **Settings** page
    linked at the top of the GitHub interface
5.  In the menu on the left side of the Settings page, within the
    **“Access”** section, click **“Collaborators”**
6.  Use the **“Manage access”** portion of this Collaborators page to
    add the course instructors via our GitHub usernames, given in the
    following table:

<table>

<thead>

</thead>

<tbody>

<tr>

<td>

Jeff
</td>

<td>

    jpowerj

</td>

</tr>

<tr>

<td>

Samyu
</td>

<td>

    samyu-vakkalanka

</td>

</tr>

<tr>

<td>

Fangzhou
</td>

<td>

    fangzhou-wang

</td>

</tr>

<tr>

<td>

Siru
</td>

<td>

    siruwuu

</td>

</tr>

</tbody>

</table>

Once this **derived** private repository has been set up on **your
GitHub account**, and you have added the instructors as collaborators,
you are all set up to **submit the URL for your newly-created repository
on Canvas!** Please submit the URL immediately after creating the repo:
this is what will allow us to see your progress and check any issues
between distribution and submission.

Then, once you have submitted the URL on Canvas, **clone *your*
newly-created repository (*not* the template owned by `jpowerj`) to your
EC2 instance to begin working!** In other words, the command you run on
EC2 should look as follows (with your GitHub username in place of
`YOUR_GH_USERNAME`):

``` bash
git clone https://github.com/YOUR_GH_USERNAME/dsan6000-hw08
```

Note that this and other `git` commands interacting with your GitHub
repository will likely require you to use a GitHub **Access Token** in
place of your password (despite the fact that `git` will ask you for
your password, the password you use to log into your GitHub account in
your browser typically will *not* work within the `git` command-line
interface).

To create this Access Token, **follow the instructions
[here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-personal-access-token-classic)**:
you can just check off all permissions (since this is a case of you
“granting” permissions to yourself – you would need to worry about
specific permissions if you were granting access to a coworker on a
project, for example!), and you don’t need to choose an expiration date
for this Access Token (though you can for extra account security).

> \[!NOTE\] \### Setting Up Your `uv` Environment
>
> In this class, to ensure that the Python libraries necessary for each
> assignment are installed on your EC2 instance, we will be using the
> [`uv` package manager](https://docs.astral.sh/uv/). Setting up `uv`
> and then activating the environment works as follows:
>
> 1.  If you have not yet installed `uv` on your EC2 instance, run the
>     following command within VSCode’s Integrated Terminal:
>
>     ``` bash
>     curl -LsSf https://astral.sh/uv/install.sh | sh
>     ```
>
> 2.  With `uv` installed, within the cloned homework directory, just
>     type `uv sync`, and `uv` will create a new Python environment
>     (within a subdirectory it will create, called `.venv`) where all
>     libraries necessary for this assignment are automatically
>     installed.
>
> 3.  Once the `uv sync` command has finished running, **activate** the
>     created environment by executing
>
>         source .venv/bin/activate`
>
> 4.  If the environment was activated successfully, the command prompt
>     in VSCode’s Integrated Terminal should now have a
>     `(dsan6000-hw08)` prefix. That is, the prompt should look like:
>
>     ``` bash
>     (dsan6000-hw08) ubuntu@ip-172-31-78-63:~/dsan6000-hw08$ 
>     ```
>
>     Instead of
>
>         ubuntu@ip-172-31-78-63:~/dsan6000-hw08$ 
>
> 5.  What we’ve done thus far means that you could now run “plain”
>     `.py` files, and the necessary libraries would be ready for use.
>     However, since we want to utilize **Jupyter notebooks** to write
>     our code, we need to register this environment as a **kernel**
>     that Jupyter can use to execute the code you write within Jupyter
>     notebook code cells. To achieve this, we’ll need the `ipykernel`
>     library, which you should now install within your `uv` environment
>     by executing the following command:
>
>     ``` bash
>     uv pip install ipykernel
>     ```
>
> 6.  Once `ipykernel` has been installed within your `uv` environment,
>     the final step is to **register** this `uv` environment with
>     Jupyter, so that it can be chosen as your desired environment
>     within Jupyter (rather than the default “base” Python
>     environment). To achieve this, execute the following command:
>
>     ``` bash
>     python -m ipykernel install --user --name=hw08-kernel
>     ```
>
> 7.  Once this command has executed successfully, your
>     assignment-specific `uv` environment is now ready for use as a
>     Jupyter kernel! Unfortunately, the only way to get VSCode to
>     detect this new kernel (so that it appears as an option when you
>     choose the kernel for a Jupyter notebook) is by reloading VSCode.
>     But, rather than closing the window and reconnecting, there’s an
>     easier approach! Oen the VSCode **Command Palette** using
>     `Ctrl+Shift+P`, then start typing “Reload”. You should see the
>     full set of commands filter as you type, leaving the option
>     **“Developer: Reload Window”** near the top. Click this command
>     and your window should reload in the same state, but now with your
>     kernel detected by VSCode.

## HW8 Task: How Much Is a Statement of Support on the UN Security Council Worth?

Using the same dataset of UN Security Council discussions you loaded and
processed using your Spark cluster in HW7, in this assignment you will
make the leap from computing summary statistics to carrying out a
full-on **Machine Learning** task in a distributed manner (using the
same Spark cluster setup).

> **Please note: The latest version of Spark that is currently
> compatible with Spark NLP is Spark version *4.1.2* (not the 4.3.0
> version we have been using thus far)**
>
> Thus, please use [**this
> page**](https://archive.apache.org/dist/spark/spark-4.1.2/) as your
> “go-to” link for **downloading Spark to your instances** via `wget`,
> rather than the main Spark download page (which does *not* provide
> version 4.1.2 as an option in the dropdown menu, sadly).

- First, building on HW7, you will utilize the **Spark cluster** with
  **two worker nodes** that you created in the first part of that
  assignment. If you **stopped** (rather than terminated) the worker
  instances you created for HW7, you can simply re-start them for this
  assignment, though you will need to remember to (a) run
  `./start-master.sh -h <Private IP>` on the master node and then (b)
  run `./start-worker.sh <Master Private IP>:7077` on each worker
  instance. If you did terminate those instances after completing HW7,
  no worries! You can follow the instructions from that assignment
  (and/or the [checklist
  slide](https://jjacobs.me/dsan6000/w08/slides.html#/in-class-demo-2-your-first-spark-cluster)
  from Week 8) to re-create your cluster for this assignment.
- Then, in place of the speech-count-by-country task from HW7, here the
  goal is for you to gain hands-on experience with a more involved
  **Machine Learning** task: taking (as it was described in class) the
  models you learned in DSAN 5300 and seeing how they can be massively
  sped-up by **distributing the model training and evaluation steps
  across multiple computers**. The content of the task is described in
  more detail in the main assignment notebook, `DSAN6000_HW08.ipynb`,
  but the summary is that you will be predicting the “return on
  investment” that countries receive – in terms of increased or
  decreased aid outlays – for making speeches with **positive**
  vs. **negative** sentiment during the UN Security Council discussions
  captured in our dataset.

Assignment submission will therefore just involve **pushing the
completed `DSAN6000_HW08.ipynb` file** to the GitHub repository on your
account, then submitting the URL for this repository on Canvas as in
previous assignments.

## References

<div id="refs" class="references csl-bib-body hanging-indent"
data-entry-spacing="0">

<div id="ref-kuziemko_how_2006" class="csl-entry">

Kuziemko, Ilyana, and Eric Werker. 2006. “[How Much Is a Seat on the
Security Council Worth? Foreign Aid and Bribery at the United
Nations](https://doi.org/10.1086/507155).” *Journal of Political
Economy* 114 (5).

</div>

<div id="ref-sakamoto_security_2026" class="csl-entry">

Sakamoto, Takuto, Tomoyuki Matsuoka, and Hiroto Ito. 2026. “[The
Security Council in Its Entirety: Unveiling 80 Years of Deliberation
Through the UNSC Meetings and Speeches
Dataset](https://doi.org/10.1093/jopres/xjag018).” *Journal of Peace
Research* 63 (4): 735–44.

</div>

<div id="ref-vreeland_political_2014" class="csl-entry">

Vreeland, James Raymond, and Axel Dreher. 2014. *[The Political Economy
of the United Nations Security Council: Money and
Influence](https://www.dropbox.com/scl/fi/f5wj913ntp3syagylhfzb/PoliticalEconomyoftheUnitedNationsSecurityCouncil.pdf?rlkey=lpybxd1ajiotijqicks3z6jcq&st=ey6ohzdn&dl=1)*.
Cambridge University Press.

</div>

</div>

------------------------------------------------------------------------

Assignment hash (SHA-256):
`5b26c2a99cc01106bbe0b455b926436447fa5a071058b17a5408ed5222f26258`
