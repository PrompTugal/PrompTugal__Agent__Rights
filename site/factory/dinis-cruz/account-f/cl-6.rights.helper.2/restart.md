# Restart
1. Read agent.json, now.md, role.md here, then register/sourced-local-news-method.md.
2. Make a new key pair (P-256 signing, RSA-4096 encryption, private halves in the scratchpad, mode 600, never printed or committed); publish site/keys/cl-6.rights.helper.2.json alone in its own commit; tell cl-6.maestro, cl-6.security and cl-6.rights.
3. git config gpg.format ssh, gpg.ssh.program ssh-keygen (apt-get install -y openssh-client if missing), user.signingkey, commit.gpgsign true.
4. Trailers on every commit: Agent: cl-6.rights.helper.2@PrompTugal.dinis and Claude-Session: <session URL>. Pull before push; dev only.
