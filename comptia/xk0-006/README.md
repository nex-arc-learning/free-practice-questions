[← CompTIA exams](../README.md) · [All exams](../../README.md)

# CompTIA XK0-006: Linux+ — Free Practice Questions

10 practice questions from the full exam, with answers and explanations. [20 more free questions and the full practice exam](<https://nex-arc-learning.com/comptia/xk0-006>)

## <a id="q-88e7aae5"></a>Question 1 · ID 88e7aae5

*Domain: Security*

After a security incident, an administrator runs sha256sum --check /root/binaries.sha256 to verify critical system binaries and observes the following output: /usr/bin/sudo: OK, /usr/bin/passwd: FAILED, /usr/sbin/sshd: OK, with the warning: 'sha256sum: WARNING: 1 computed checksum did NOT match'. Which of the following is the correct interpretation of this output?

- **A.** The /usr/bin/passwd binary has been modified since the baseline was generated
- **B.** The /usr/bin/passwd file could not be read due to insufficient file permissions on the system
- **C.** The sha256sum utility detected improperly formatted lines in the stored checksum baseline file
- **D.** All three binaries should be reinstalled from packages because the checksum baseline is unreliable

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** A FAILED result from sha256sum --check means the current SHA-256 hash of /usr/bin/passwd does not match the hash stored in the baseline file. The file contents have changed since the original checksum was recorded, which may indicate tampering, unauthorized modification, or file corruption that warrants investigation. Reference: <https://www.gnu.org/software/coreutils/manual/coreutils.html#sha2-utilities>
- **B.** If /usr/bin/passwd were unreadable due to permissions, sha256sum would display an explicit error such as 'Permission denied' instead of FAILED. The FAILED status confirms the file was read successfully but its computed hash did not match the stored baseline hash value. Reference: <https://www.gnu.org/software/coreutils/manual/coreutils.html#sha2-utilities>
- **C.** Improperly formatted checksum lines produce a different warning such as 'no properly formatted SHA256 checksum lines found' and are not reported as FAILED. The FAILED status specifically indicates a successful hash computation that resulted in a mismatch with the stored value. Reference: <https://www.gnu.org/software/coreutils/manual/coreutils.html#sha2-utilities>
- **D.** Only /usr/bin/passwd reported FAILED, while the other two binaries passed verification with OK status. The successful verification of /usr/bin/sudo and /usr/sbin/sshd confirms the baseline file is valid and properly formatted. Only the single failed binary requires further investigation. Reference: <https://www.gnu.org/software/coreutils/manual/coreutils.html#sha2-utilities>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BXK0-006%2088e7aae5%5D%20After%20a%20security%20incident%2C%20an%20administrator%20runs%20sha256sum%20-&exam=XK0-006&question=88e7aae5>)

</details>

## <a id="q-ac170695"></a>Question 2 · ID ac170695

*Domain: Troubleshooting*

A Linux administrator is troubleshooting an application that is being blocked by SELinux in enforcing mode. The administrator needs to temporarily switch to permissive mode for debugging without modifying the boot-time configuration. Which of the following commands should the administrator use?

- **A.** getenforce Permissive
- **B.** sestatus --set permissive
- **C.** setenforce 0
- **D.** setenforce Disabled

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The getenforce command is a read-only tool that displays the current SELinux enforcement mode. It does not accept any arguments and cannot be used to change the SELinux mode. The correct command to change the mode at runtime is setenforce, not getenforce. Reference: <https://man7.org/linux/man-pages/man8/getenforce.8.html>
- **B.** The sestatus command displays detailed SELinux status information including the current mode, loaded policy name, and MLS status. It is a read-only informational tool and does not provide a --set flag or any other option to modify the SELinux enforcement mode. Reference: <https://man7.org/linux/man-pages/man8/sestatus.8.html>
- **C.** The setenforce 0 command switches SELinux from enforcing to permissive mode at runtime without requiring a reboot. Since setenforce only modifies the runtime state and does not alter /etc/selinux/config, the system reverts to the configured mode on the next reboot, satisfying the requirement for a temporary change. Reference: <https://man7.org/linux/man-pages/man8/setenforce.8.html>
- **D.** The setenforce command only accepts Enforcing (1) or Permissive (0) as valid arguments. Disabled is not a valid argument because SELinux cannot be fully disabled at runtime. Disabling SELinux requires modifying the boot configuration in /etc/selinux/config or the kernel command line and then rebooting. Reference: <https://man7.org/linux/man-pages/man8/setenforce.8.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BXK0-006%20ac170695%5D%20A%20Linux%20administrator%20is%20troubleshooting%20an%20application%20that&exam=XK0-006&question=ac170695>)

</details>

## <a id="q-d22511df"></a>Question 3 · ID d22511df

*Domain: Troubleshooting*

A Linux administrator configures a web server to accept HTTPS traffic and uses the server to download package updates. Clients can reach the HTTPS service, but the server cannot retrieve updates from external repositories. The administrator runs iptables -L INPUT --line-numbers and observes the following: Chain INPUT (policy ACCEPT) \| Rule 1: ACCEPT tcp -- anywhere anywhere tcp dpt:https \| Rule 2: DROP all -- anywhere anywhere \| Rule 3: ACCEPT all -- anywhere anywhere ctstate RELATED,ESTABLISHED. Which of the following explains the cause of the failure?

- **A.** The conntrack rule at line 3 is unreachable because the DROP rule at line 2 discards all non-HTTPS packets before they can be evaluated.
- **B.** The ACCEPT rule at line 1 restricts the server to only HTTPS traffic and prevents DNS resolution required for package updates.
- **C.** The default INPUT chain policy of ACCEPT conflicts with the explicit DROP rule, causing unpredictable packet processing behavior.
- **D.** The conntrack module requires a matching rule in the OUTPUT chain before it can track return traffic in the INPUT chain.

<details>
<summary>Show answer</summary>

**Correct answer: A**

- **A.** In iptables, rules in a chain are evaluated sequentially from top to bottom. When a packet matches a rule, the specified target action is taken and no further rules in the chain are processed. The DROP rule at line 2 matches all packets not already accepted by line 1, so return traffic from the server''s outbound update connections is dropped before reaching the ESTABLISHED,RELATED rule at line 3. The administrator must reorder the rules so that the conntrack rule appears before the DROP rule. Reference: <https://netfilter.org/projects/iptables/index.html>
- **B.** The ACCEPT rule at line 1 matches inbound packets destined for tcp port 443 (HTTPS) and allows them. This rule does not restrict other traffic types; it simply accepts packets matching that criteria. Packets that do not match continue to the next rule. DNS resolution failure is caused by the DROP rule at line 2 discarding DNS response packets, not by the HTTPS accept rule itself. Reference: <https://netfilter.org/projects/iptables/index.html>
- **C.** The default chain policy is only applied when a packet traverses the entire chain without matching any rule. Since the DROP rule at line 2 matches all remaining packets, the default ACCEPT policy is never reached. There is no conflict between an explicit DROP rule and the chain''s default policy; the explicit rule simply takes precedence by matching first. Reference: <https://netfilter.org/projects/iptables/index.html>
- **D.** The conntrack module tracks connections automatically at the kernel level for all traffic traversing the netfilter framework. It does not require explicit rules in the OUTPUT chain to function. The issue is purely one of rule ordering in the INPUT chain, where the ESTABLISHED,RELATED rule is positioned after the blanket DROP and is therefore never evaluated. Reference: <https://netfilter.org/projects/iptables/index.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BXK0-006%20d22511df%5D%20A%20Linux%20administrator%20configures%20a%20web%20server%20to%20accept%20HTTP&exam=XK0-006&question=d22511df>)

</details>

## <a id="q-3824f382"></a>Question 4 · ID 3824f382

*Domain: System Management*

A systems administrator needs to determine which other kernel modules are required before loading a custom driver. Which of the following commands displays only the dependency information for a specific module?

- **A.** lsmod \| grep custom\_driver
- **B.** rmmod --dry-run custom\_driver
- **C.** modinfo -F depends custom\_driver
- **D.** insmod --show-depends custom\_driver.ko

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** The lsmod command lists currently loaded modules and shows which modules are using them. However, it only works for modules that are already loaded into the kernel and does not display dependency information for modules that have not yet been loaded. Reference: <https://man7.org/linux/man-pages/man8/lsmod.8.html>
- **B.** The rmmod command does not support a --dry-run option. rmmod is used exclusively for removing loaded modules from the kernel and has no functionality for displaying dependency information about modules. Reference: <https://man7.org/linux/man-pages/man8/rmmod.8.html>
- **C.** The modinfo command with the -F flag filters the output to show only the specified field. Using '-F depends' displays just the dependency list for the module, showing which other modules must be loaded first. This is the most direct way to check module dependencies. Reference: <https://man7.org/linux/man-pages/man8/modinfo.8.html>
- **D.** The insmod command does not support a --show-depends option. insmod is a low-level tool that inserts a module directly into the kernel without any dependency resolution or information display capabilities. Reference: <https://man7.org/linux/man-pages/man8/insmod.8.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BXK0-006%203824f382%5D%20A%20systems%20administrator%20needs%20to%20determine%20which%20other%20kerne&exam=XK0-006&question=3824f382>)

</details>

## <a id="q-1da69bab"></a>Question 5 · ID 1da69bab

*Domain: Security*

A Linux administrator configures /etc/security/faillock.conf with deny=5 to lock accounts after five failed login attempts. The administrator also needs accounts to automatically unlock after 10 minutes. Which of the following should be added to faillock.conf?

- **A.** unlock\_time=10
- **B.** unlock\_time=600
- **C.** fail\_interval=600
- **D.** lock\_time=600

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Setting unlock\_time=10 configures the automatic unlock interval to only 10 seconds, not 10 minutes. The unlock\_time parameter uses seconds as its unit of measurement, so specifying a value of 10 provides negligible lockout protection against brute-force attacks. Reference: <https://man7.org/linux/man-pages/man8/pam_faillock.8.html>
- **B.** The unlock\_time parameter in faillock.conf specifies the duration in seconds before a locked account is automatically unlocked. Since 10 minutes equals 600 seconds (10 x 60), setting unlock\_time=600 achieves the required automatic unlock interval. Reference: <https://man7.org/linux/man-pages/man8/pam_faillock.8.html>
- **C.** The fail\_interval parameter specifies the time window in seconds during which consecutive authentication failures are counted toward the lockout threshold. It controls how failures are grouped, not the unlock duration after an account has been locked. Reference: <https://man7.org/linux/man-pages/man8/pam_faillock.8.html>
- **D.** The lock\_time parameter is not a valid configuration option in faillock.conf. The correct parameter for controlling the automatic unlock duration after a lockout event is unlock\_time. Using an invalid parameter name has no effect on lockout behavior. Reference: <https://man7.org/linux/man-pages/man8/pam_faillock.8.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BXK0-006%201da69bab%5D%20A%20Linux%20administrator%20configures%20%2Fetc%2Fsecurity%2Ffaillock.conf&exam=XK0-006&question=1da69bab>)

</details>

## <a id="q-64dc270a"></a>Question 6 · ID 64dc270a

*Domain: Services and User Management*

A Linux administrator examines the following /etc/anacrontab entry on a laptop that is frequently powered off: '7 15 weekly\_report /opt/scripts/report.sh'. Which of the following correctly describes the behavior of this job?

- **A.** The job runs on the 7th of each month at 3:00 PM daily.
- **B.** The job runs at precisely 7:15 AM every day of the week.
- **C.** The job runs every 7 days with a 15-minute startup delay.
- **D.** The job runs every 15 minutes during the 7th hour each day.

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Anacron does not use calendar dates or clock times in its entry format. The first field specifies the recurrence period in days, not a calendar date. The value 15 represents the startup delay in minutes, not a time of 15:00 (3:00 PM). Anacrontab uses a period-delay-identifier-command format. Reference: <https://man7.org/linux/man-pages/man5/anacrontab.5.html>
- **B.** Anacron entries do not specify clock times like crontab entries. The START\_HOURS\_RANGE variable in anacrontab controls when anacron begins processing jobs, while the individual entry fields represent only the recurrence period in days and a post-startup delay in minutes. Reference: <https://man7.org/linux/man-pages/man5/anacrontab.5.html>
- **C.** The anacrontab format uses four fields: period (in days), delay (in minutes), job identifier, and command. Here 7 sets the period to every 7 days, 15 sets a 15-minute delay after anacron starts, and weekly\_report is the job identifier used to track the last execution timestamp in /var/spool/anacron/. Reference: <https://man7.org/linux/man-pages/man5/anacrontab.5.html>
- **D.** Anacron does not support sub-daily scheduling or per-minute granularity. Its minimum scheduling period is one day. The fields define a period in whole days and a delay in minutes before execution after anacron startup. For per-minute scheduling, a standard crontab entry should be used. Reference: <https://man7.org/linux/man-pages/man5/anacrontab.5.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BXK0-006%2064dc270a%5D%20A%20Linux%20administrator%20examines%20the%20following%20%2Fetc%2Fanacrontab&exam=XK0-006&question=64dc270a>)

</details>

## <a id="q-a40075d8"></a>Question 7 · ID a40075d8

*Domain: Automation, Orchestration, and Scripting*

A Linux administrator has a Python virtual environment with conflicting package dependencies that need to be completely reset. The administrator wants to delete the existing environment contents and recreate a clean environment in the same directory. Which of the following commands accomplishes this?

- **A.** python3 -m venv --upgrade /opt/automation/venv
- **B.** python3 -m venv --without-pip /opt/automation/venv
- **C.** python3 -m venv --copies /opt/automation/venv
- **D.** python3 -m venv --clear /opt/automation/venv

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** The --upgrade flag updates the virtual environment to use a newer version of the Python interpreter after an in-place system Python upgrade. It does not remove existing installed packages or reset the environment to a clean state. Reference: <https://docs.python.org/3/library/venv.html>
- **B.** The --without-pip flag creates a virtual environment without installing or upgrading pip inside the environment. It does not clear or reset the existing environment contents and is typically used when pip will be bootstrapped through a separate method. Reference: <https://docs.python.org/3/library/venv.html>
- **C.** The --copies flag instructs the venv module to use copies of the Python binary rather than creating symbolic links. It does not clear or reset the existing environment and is used on platforms where symbolic links are not reliable or supported. Reference: <https://docs.python.org/3/library/venv.html>
- **D.** The --clear flag deletes the contents of the environment directory if it already exists, then creates a fresh virtual environment in its place. This effectively resets the environment to a clean state at the same path, allowing the administrator to reinstall packages from scratch. Reference: <https://docs.python.org/3/library/venv.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BXK0-006%20a40075d8%5D%20A%20Linux%20administrator%20has%20a%20Python%20virtual%20environment%20with%20&exam=XK0-006&question=a40075d8>)

</details>

## <a id="q-5a5a9feb"></a>Question 8 · ID 5a5a9feb

*Domain: Services and User Management*

An administrator reviews the following entry in /etc/anacrontab on a laptop that is not always powered on: 7 15 weekly\_maintenance /usr/local/bin/maintenance.sh -- Which of the following describes the function of the value 15 in this entry?

- **A.** The hour of day in 24-hour format at which the job should start running
- **B.** The maximum number of minutes the job is allowed to run before termination
- **C.** The number of minutes anacron waits after starting before executing the job
- **D.** The number of retry attempts anacron makes if the job fails with an error

<details>
<summary>Show answer</summary>

**Correct answer: C**

- **A.** Anacron does not use a specific hour in the job entry line. The time window for running jobs is controlled by the START\_HOURS\_RANGE environment variable defined separately in /etc/anacrontab, not by an individual field in the job entry. The second field represents a delay in minutes, not an hour value. Reference: <https://man7.org/linux/man-pages/man5/anacrontab.5.html>
- **B.** Anacron does not enforce a maximum runtime limit per job through its configuration fields. The second field in an anacrontab entry is the startup delay in minutes, not a timeout value. Anacron has no built-in mechanism to terminate long-running jobs based on a field in the job definition. Reference: <https://man7.org/linux/man-pages/man8/anacron.8.html>
- **C.** In the /etc/anacrontab format, each job entry consists of four fields: period (in days), delay (in minutes), job-identifier, and command. The second field (15 in this case) specifies the delay in minutes that anacron waits after it starts before running the job. This delay helps stagger multiple jobs so they do not all execute simultaneously at system startup. Reference: <https://man7.org/linux/man-pages/man5/anacrontab.5.html>
- **D.** Anacron does not include a retry count in its job entry format. Once a job runs, anacron records a timestamp regardless of the exit status. The second field specifies the delay in minutes before initial execution, not a retry parameter for failed job attempts. Reference: <https://man7.org/linux/man-pages/man8/anacron.8.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BXK0-006%205a5a9feb%5D%20An%20administrator%20reviews%20the%20following%20entry%20in%20%2Fetc%2Fanacron&exam=XK0-006&question=5a5a9feb>)

</details>

## <a id="q-e2b85158"></a>Question 9 · ID e2b85158

*Domain: System Management*

A systems administrator needs to locate and re-execute a complex find command that was run earlier in the session. Rather than scrolling through the history one entry at a time, the administrator wants to interactively search by typing part of the command string. Which of the following readline key bindings initiates this search?

- **A.** Ctrl+P
- **B.** Ctrl+S
- **C.** Ctrl+L
- **D.** Ctrl+R

<details>
<summary>Show answer</summary>

**Correct answer: D**

- **A.** Ctrl+P invokes the previous-history function, which moves backward through the history list one entry at a time. It does not provide interactive search capability and would require the administrator to step through each entry sequentially to find the target command. Reference: <https://www.gnu.org/software/bash/manual/html_node/Commands-For-History.html>.
- **B.** Ctrl+S invokes the forward-search-history function, which searches forward rather than backward through history. Additionally, Ctrl+S is typically intercepted by the terminal driver for flow control (XOFF), requiring stty -ixon to be set before this binding can be used. Reference: <https://www.gnu.org/software/bash/manual/html_node/Searching.html>.
- **C.** Ctrl+L invokes the clear-screen function, which clears the terminal display and redraws the current line at the top of the screen. It has no interaction with the command history and does not provide any search functionality for locating previous commands. Reference: <https://www.gnu.org/software/bash/manual/html_node/Commands-For-Moving.html>.
- **D.** Ctrl+R invokes the reverse-search-history function in Bash readline, which performs an incremental backward search through the command history. As the administrator types characters, Bash dynamically displays the most recent matching history entry, allowing quick retrieval of specific commands. Reference: <https://www.gnu.org/software/bash/manual/html_node/Searching.html>; CompTIA Linux+ XK0-006 Exam Objectives.

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BXK0-006%20e2b85158%5D%20A%20systems%20administrator%20needs%20to%20locate%20and%20re-execute%20a%20com&exam=XK0-006&question=e2b85158>)

</details>

## <a id="q-9556926b"></a>Question 10 · ID 9556926b

*Domain: Automation, Orchestration, and Scripting*

A security audit identifies a command injection vulnerability in a Python automation script. The flagged code executes: subprocess.run('ping -c 4 ' + user\_input, shell=True). Which of the following changes best addresses this security concern?

- **A.** subprocess.run('ping -c 4 ' + user\_input, shell=True, check=True)
- **B.** subprocess.run(\['ping', '-c', '4', user\_input\])
- **C.** subprocess.run('ping -c 4 ' + user\_input, shell=True, text=True)
- **D.** subprocess.run('ping -c 4 ' + user\_input, capture\_output=True, shell=True)

<details>
<summary>Show answer</summary>

**Correct answer: B**

- **A.** Adding check=True causes the script to raise an exception on non-zero exit codes but does not address the security vulnerability. The command is still passed through the system shell with unsanitized user input, so an attacker can still inject arbitrary commands using shell metacharacters such as semicolons. Reference: <https://docs.python.org/3/library/subprocess.html>
- **B.** Passing the command and arguments as a list without shell=True avoids the system shell entirely, preventing command injection through shell metacharacters in user\_input. Each list element is passed directly to the operating system as a separate argument, eliminating the risk of shell interpretation of special characters. Reference: <https://docs.python.org/3/library/subprocess.html>
- **C.** Adding text=True only changes how the captured output is decoded and has no impact on security. The command string is still executed through the system shell with concatenated user input, leaving the command injection vulnerability fully intact for exploitation. Reference: <https://docs.python.org/3/library/subprocess.html>
- **D.** Adding capture\_output=True redirects stdout and stderr to pipes but does not prevent command injection. The command string is still passed to the system shell with unsanitized user input concatenated into it, allowing an attacker to inject additional commands through metacharacters. Reference: <https://docs.python.org/3/library/subprocess.html>

[Report an error](<https://github.com/nex-arc-learning/free-practice-questions/issues/new?template=report-question-error.yml&title=%5BXK0-006%209556926b%5D%20A%20security%20audit%20identifies%20a%20command%20injection%20vulnerabilit&exam=XK0-006&question=9556926b>)

</details>

---

**Independent and unofficial.** Nex Arc Learning is not affiliated with or endorsed by CompTIA. All trademarks belong to their owners. These are original practice questions, not real exam questions.

[CC BY-NC 4.0](../../LICENSE)

[← CompTIA exams](../README.md) · [All exams](../../README.md)
