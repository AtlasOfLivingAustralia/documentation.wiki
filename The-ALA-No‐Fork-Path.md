Within the **Atlas of Living Australia (ALA)** ecosystem, we share a large and evolving codebase.

While forking the ALA code is always technically possible, experience from the wider free-libre-open-source world shows that **forks should be the last resort**. In most cases, they create more problems than they solve.

---

## Problems with Forking

1. **Community fragmentation and duplicated effort**
   - Forks split developers and users into separate projects.
   - Bugs, improvements, and discussions get duplicated instead of shared.
   - Empirical studies show that most forks either fail or end up abandoned.
   🔗 [Carnegie Mellon University – *Why Do Hard Forks Happen?* (2020)](https://www.cs.cmu.edu/~shuruiz/paper/icse20-hardfork.pdf)

2. **Maintenance burden**
   - A fork means taking full responsibility for bug fixes, documentation, security patches, and upgrades.
   - Over time this creates **technical debt** and slows down innovation.
   🔗 [Salesforce Engineering – *No Forking Way* (2017)](https://engineering.salesforce.com/no-forking-way-dc5fa842649b/)

3. **Security risks**
   - Forks often lag behind the original in applying upstream security fixes.
   - This can expose users to vulnerabilities that have already been solved in the main project.
   🔗 [Patchstack – *Securing Open Source Forks* (2023)](https://patchstack.com/articles/securing-open-source-forks/)

4. **Cultural cost**
   - Forking is seen in open-source culture as a breakdown of collaboration.
   - It requires continuous justification and tends to harm trust within the community.
   🔗 [Eric S. Raymond – *Homesteading the Noosphere* (1999), section *Taboos against forking*](http://www.catb.org/esr/writings/homesteading/homesteading/ar01s07.html)
   🔗 [Karl Fogel – *Producing Open Source Software*, “Forks” chapter](https://producingoss.com/en/forks.html)

Looking back at more than ten years of LA community experience, the forks that have taken place have consistently shown us the risks and problems described above.

---

## Forks as Short-Term Reactions

Forking often feels like a quick or even “ingenious” way to solve a problem.
However, experience shows that this is usually a **short-term reaction** rather than a sustainable strategy:

- A fork can look like the fastest path forward, but it often creates **technical debt** and **extra maintenance work**.
- It may appear innovative at first, yet it usually **divides effort** and slows down long-term progress.
- Mature open-source communities tend to measure success not by how many forks exist, but by how well contributors collaborate **upstream**.

> Choosing collaboration over forking reflects the maturity of a community that values shared progress over duplicated effort.

---

## ✅ Better Alternatives

Before considering a fork, it is almost always better to:
- Contribute changes **upstream ALA code** (via pull requests or shared design discussions).
- Use **optional configuration functionalities**.  
- Maintain a **temporary private branch** only until upstream accepts or rejects the change.

---

## 📖 Conclusion

Forking may seem like the fastest path, but in reality it often leads to wasted effort, higher maintenance costs, security issues, and divided communities.
The ALA community thrives when we work together — so let’s keep forks as a **last resort** and prioritize **collaboration with ALA upstream code**.
