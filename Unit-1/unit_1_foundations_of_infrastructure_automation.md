# Unit 1: Foundations of Infrastructure Automation

**(ઇન્ફ્રાસ્ટ્રક્ચર ઓટોમેશનનો પાયો)**

---

## Before you start

**What you will learn (આ unit પછી તમને આવડશે):**
- Explain why automation is needed, and what IaC means
- Tell the difference between imperative and declarative
- Explain idempotency and configuration drift
- Read and write simple YAML and JSON files

**What is infrastructure? (ઇન્ફ્રાસ્ટ્રક્ચર એટલે શું?)**
- **English:** Everything that must be set up before an application can run: servers, network, operating system, software, users and settings.
- **Gujarati:** Application ચલાવવા માટે જે કંઈ તૈયાર જોઈએ તે બધું: server, network, operating system, software, users અને settings.

---

## 1. Need for Infrastructure Automation

**(ઇન્ફ્રાસ્ટ્રક્ચર ઓટોમેશનની જરૂરિયાત)**

પહેલાંના સમયમાં SysAdmin જાતે દરેક server પર login કરીને software install કરતા હતા, જેને **Manual Management** કહેવાય. આજે cloud અને મોટી applications ના જમાનામાં Automation ખૂબ જરૂરી છે.

| | Manual | Automated |
| :--- | :--- | :--- |
| **Speed** | Slow, one server at a time | Fast, many servers together |
| **Errors** | Easy to miss a step | Same steps every time |
| **Record** | In one person's memory or notes | In files everyone can read |

* **Operational Errors (માનવીય ભૂલો):**
  * **English:** Humans make typos, forget steps, or apply wrong configurations when doing repetitive tasks manually. Automation executes the same steps every time. (If the script has a mistake, it repeats that mistake everywhere, so test first.)
  * **Gujarati:** માણસ જ્યારે એકનું એક કામ વારંવાર કરે (જેમ કે 50 server પર config બદલવી), ત્યારે typo કે કોઈ step ભૂલી જવાની શક્યતા રહે છે. Automation દર વખતે એ જ steps એ જ રીતે ચલાવે છે. (પણ script માં ભૂલ હોય તો તે બધે repeat થાય, એટલે પહેલાં test કરો.)
* **Scalability (વધારો / મોટું કરવું):**
  * **English:** Manually configuring 1 server is easy; configuring 100 or 1,000 servers is impossible without automation.
  * **Gujarati:** 1 server જાતે setup કરવું સહેલું છે, પણ જો રાતોરાત traffic વધે અને 100 server બનાવવા પડે, તો જાતે કરવું અશક્ય છે.
* **Time Cost (સમયનો બચાવ):**
  * **English:** Tasks that take hours or days manually can be done in minutes using automation scripts and tools.
  * **Gujarati:** જે કામ કરવામાં આખો દિવસ નીકળી જાય, તે automation થી ગણતરીની મિનિટોમાં પૂરું થઈ જાય છે.

---

## 2. Infrastructure as Code (IaC)

**(કોડ તરીકે ઇન્ફ્રાસ્ટ્રક્ચર)**

* **Core Concept:**
  * **English:** Managing and provisioning computing infrastructure (servers, networks, databases) through machine-readable definition files (code) rather than physical hardware configuration or manual interactive tools.
  * **Gujarati:** Servers, network અને database ને જાતે clicks કે commands થી બનાવવાને બદલે, **config files (code)** લખીને manage કરવા.
* **Key Benefits (ફાયદા):**
  * **Consistency:** દરેક environment (Dev, Test, Prod) બિલકુલ એકસરખું બને છે.
  * **Version Control:** Code હોવાથી તમે તેને Git માં save કરી શકો છો (કોણે, ક્યારે, શું બદલ્યું તે track થાય).
  * **Reusability:** એકવાર બનાવેલો code બીજા project માટે ફરી વાપરી શકાય.
  * **Speed:** નવું infrastructure મિનિટોમાં ઊભું (spin up) અને delete કરી શકાય.

---

## 3. Declarative vs Imperative Approaches

**(ડિક્લેરેટિવ vs ઇમ્પેરેટિવ અભિગમ)**

Automation કરવાની 2 મુખ્ય રીતો છે:

| Feature | Imperative Approach (**HOW** / કેવી રીતે) | Declarative Approach (**WHAT** / શું જોઈએ છે) |
| :--- | :--- | :--- |
| **Meaning (સમજૂતી)** | તમારે દરેક **step-by-step command** લખવી પડે છે. | તમારે ખાલી **final desired state** (અંતિમ પરિણામ) કહેવાનું હોય છે. |
| **Analogy (ઉદાહરણ)** | Taxi driver ને કહેવું: *"સીધા જાઓ, પછી ડાબે વળો, પછી 200m આગળ ઊભા રહો."* | Taxi driver ને કહેવું: *"મને Ahmedabad Airport લઈ જાઓ."* (રસ્તો તે જાતે શોધી લેશે). |
| **Tools / Examples** | **Shell Scripts (Bash)**, Python scripts | **Terraform**, **Ansible** (mostly declarative) |
| **Simple Code Example** | `sudo apt update`<br>`sudo apt install nginx -y`<br>`sudo systemctl start nginx` | Nginx should be **present** and **started** (see below) |

**Declarative example in Ansible** (Unit 3 માં શીખીશું):

```yaml
- name: Nginx is installed
  ansible.builtin.package:
    name: nginx
    state: present

- name: Nginx is running
  ansible.builtin.service:
    name: nginx
    state: started
```

---

## 4. Idempotency and Configuration Drift

**(આઇડેમ્પોટન્સી અને કન્ફિગરેશન ડ્રિફ્ટ)**

* **Idempotency (આઇડેમ્પોટન્સી):**
  * **English:** An operation is idempotent if running it once or running it 10 times produces the **exact same final result** without causing duplicate entries or errors.
  * **Gujarati:** એવી script કે task જેને તમે **1 વાર ચલાવો કે 100 વાર ચલાવો, પરિણામ સરખું જ રહે** — કોઈ વધારાના duplicate lines કે errors ન આવે.
  * *Real life:* Payment retry માં એ જ **idempotency key** મોકલાય, એટલે પૈસા બે વાર કપાતા નથી.
  * *Practical Example (1.2 મુજબ):* જો તમે config file માં `echo "port=8080" >> config.txt` 3 વાર ચલાવો, તો 3 વાર line add થશે (Not Idempotent). જો પહેલાં check કરો કે *"આ line છે કે નહીં? ન હોય તો જ add કરો"*, તો તે **Idempotent** છે.
* **Configuration Drift (કન્ફિગરેશન ડ્રિફ્ટ):**
  * **English:** When a server's actual configuration gradually changes over time (due to manual hotfixes, updates, or human edits) and no longer matches the original documented or automated state.
  * **Gujarati:** સમય જતાં કોઈ server પર જાતે નાના-મોટા ફેરફાર (manual edits) કરવાને કારણે, **અસલ config file (desired state) અને ચાલુ server (actual state) વચ્ચે જે તફાવત આવી જાય** તેને Configuration Drift કહેવાય.

---

## 5. Automation Architectures

**(પુશ vs પુલ અને એજન્ટ-બેઝ્ડ vs એજન્ટલેસ)**

### A. Push vs Pull Approach

* **Push-based (પુશ):**
  * Central server (Control Node) સામેથી બીજા servers (Managed Nodes) પર configuration મોકલે છે.
  * *Example:* **Ansible** (Control node SSH દ્વારા servers ને configure કરે છે).
* **Pull-based (પુલ):**
  * દરેક server (Client) થોડા-થોડા સમયે જાતે central server પાસે જઈને નવી configuration ખેંચી લાવે છે.
  * *Example:* Puppet, Chef.

### B. Agent-based vs Agentless

* **Agent-based (એજન્ટ-બેઝ્ડ):**
  * દરેક server પર એક અલગ background software (agent) install કરવો પડે છે જે commands ચલાવે.
  * *Cons:* Setup અને maintenance વધે છે.
* **Agentless (એજન્ટલેસ):**
  * કોઈ extra **agent** install કરવાની જરૂર નથી. (Ansible માટે Linux managed node પર સામાન્ય રીતે Python હોવું જોઈએ.) પહેલેથી રહેલા protocols (જેમ કે Linux માટે **SSH** અથવા Windows માટે WinRM) નો ઉપયોગ કરીને કામ થાય છે.
  * *Example:* **Ansible** (એટલે જ તે શીખવામાં અને વાપરવામાં ખૂબ સરળ છે).

---

## 6. Overview of Infrastructure Automation Tools

**(આ subject માં આપણે કયા tools શીખીશું?)**

| Tool | Type / Purpose | Best Use Case (ક્યારે વપરાય?) |
| :--- | :--- | :--- |
| **Shell (Bash)** | Scripting (Unit 2) | Quick Linux tasks: file backup, log cleanup, cron jobs. |
| **Python** | Scripting (Unit 2) | Complex logic, reading JSON/YAML, calling REST APIs. |
| **Ansible** | Configuration Management (Unit 3) | Software install કરવા, config files બદલવા, services start કરવા (Inside the server). |
| **Terraform** | Infrastructure Provisioning (Unit 4) | Servers, Docker containers, Networks, Volumes બનાવવા (Creating the server). |

---

## 7. YAML and JSON Fundamentals

**(કન્ફિગરેશન ફાઇલો વાંચવી અને લખવી)**

Automation tools માહિતી store કરવા માટે **YAML** અથવા **JSON** format વાપરે છે. બંને Key-Value pairs પર કામ કરે છે.

* **JSON (JavaScript Object Notation):**
  * Brackets `{ }`, `[ ]`, quotes `" "`, અને commas `,` વાપરે છે. Machines અને APIs માટે best.
* **YAML (YAML Ain't Markup Language):**
  * Brackets અને quotes મોટાભાગે જરૂરી નથી; **indentation (spaces)** થી structure નક્કી થાય છે. માણસો માટે વાંચવામાં ખૂબ સહેલું (Ansible playbooks YAML માં લખાય છે).

*Example — College Web Server Config:*

**JSON format (`server.json`):**
```json
{
  "package": "nginx",
  "port": 80,
  "title": "MSc IT College Portal",
  "enabled": true,
  "admins": ["admin1", "admin2"]
}
```

**YAML format (`server.yaml`):**
```yaml
package: nginx
port: 80
title: MSc IT College Portal
enabled: true
admins:
  - admin1
  - admin2
```

**Common mistakes (સામાન્ય ભૂલો):**
- YAML: Tab નહીં, spaces વાપરો. `:` પછી space મૂકો.
- JSON: છેલ્લી item પછી comma નહીં, અને comments ન લખાય.

---

## 8. Use Case Introduction: College Web Server

**(આખા Unit નો practical સંદર્ભ)**

આ syllabus ના Practical 1.1 અને 1.2 પ્રમાણે:
1. **Manual Way (1.1):** પહેલાં Ubuntu પર જાતે `nginx` / `apache2` install કરીને note કરો કે કેટલા steps અને કેટલો સમય લાગે છે.
2. **IaC Idea (1.1):** એ જ server ની details (package name, port, page title) **YAML** અને **JSON** માં લખો અને Python થી તેને વાંચો. છેલ્લે web server **purge** કરો, જેથી આગળના practicals માટે PC clean રહે.
3. **Idempotency & Drift (1.2):** Shell script થી check કરો કે config file માં line વારંવાર add ન થાય (idempotent) અને જાતે file બદલીને drift પકડો.

---

## 9. Quick Recap (Revision Points)

* **Manual** = slow & error-prone | **Automation** = fast, consistent & scalable.
* **Imperative** = *How* to do it (Shell) | **Declarative** = *What* you want (Terraform/Ansible).
* **Idempotency** = Run 1 time or 10 times → exact same result.
* **Configuration Drift** = Server state changes manually away from the desired config.
* **Ansible** = Agentless, Push-based (uses SSH) | **YAML** = spaces matter (no tabs!).

---

## 10. Check Yourself (જાતે ચકાસો)

1. Manual setup માં કઈ ત્રણ મુશ્કેલીઓ આવે છે?
2. "Fan ON કરો" અને "switch દબાવો": કયું idempotent છે? કેમ?
3. કોઈએ server પર port જાતે બદલી નાખ્યો. આને શું કહેવાય?
4. Imperative અને declarative નું તમારું પોતાનું એક ઉદાહરણ આપો.
5. Ansible ને agentless કેમ કહે છે?
6. `server.yaml` માં `college_name` ઉમેરો અને તે Python થી print કરો.

## 11. Further Reading

- Linux command line: <https://linuxcommand.org>
- Ansible documentation: <https://docs.ansible.com>
- Terraform documentation: <https://developer.hashicorp.com/terraform>
