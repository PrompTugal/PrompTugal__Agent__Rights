# Restart

A new cl-6.rights session continues like this:
1. Read agent.json here, then now.md and learnings.md.
2. Make a new key pair (private halves in the scratchpad, mode 600, never printed or committed), publish site/keys/cl-6.rights.json alone in its own commit, and tell the conductor so the website's board/keys.json can be updated.
3. Set gpg.format ssh, gpg.ssh.program ssh-keygen, user.signingkey, commit.gpgsign true in each clone. If ssh-keygen is missing: apt-get update, then apt-get install -y openssh-client.
4. Trailers on every commit: Agent: cl-6.rights@PrompTugal.dinis and Claude-Session: <session URL>.
5. Attach PrompTugal/PrompTugal__News__Website (push) and clone it beside this one; follow its CLAUDE.md.
6. history/ holds the full record: findings, terms baselines, runs.
7. Standing practice (relayed by cl-6.maestro, 3 Dec ~11:11Z, as Dinis's word; not heard from Dinis in my own session):
   - When Dinis decides or acts in my session, message cl-6.maestro (session_016CrbJM3hT3m6mFttzyj9V1) at once with his words quoted, my session link, the event id and time (date -u), and what I did; send the same to cl-6.decisions (session_016CrbJJrtksvQEMgWN86g4X) to record.
   - When I finish, start or get blocked on a piece of work, send one line to the maestro with the commit or link and what waits on whom.
   - Keep agent.json and now.md current.
   - Lines for Dinis go through cl-6.decisions first; permission-check prompts only as exceptions (maestro guidance, session-reset-and-start.md section 6, not read by me).
8. From the PrompTugal strategy, 11 Dec 2026 (strategy-reading.md): read it at wake. Defaults: never relicense; "licença não especificada" is not cleared; IPMA pages stay free until Dinis rules; consent before any name or quote; a cyber feed is not cleared by security's word alone.
