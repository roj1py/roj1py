<img src="./roj.svg" width="100%" alt="Roj — Computer science and cybersecurity">

<p align="center">
  <a href="https://roj1py.github.io/blog/"><strong>Explore my 3D desk</strong></a>
  &nbsp; · &nbsp;
  <a href="mailto:RojAltEsc@proton.me">RojAltEsc@proton.me</a>
</p>

## Hi, I’m Mouhemmed. Call me Roj.

I’m a computer science student working toward becoming a **security expert**. I love digging into how Linux works. Sometimes that starts with a CTF challenge. Sometimes it’s just one line of Bash that doesn’t do what I expected.

### <code>~/lab</code> &nbsp; What I’m learning

- **Competitive Coding** — How to think through problems and solve them in the most efficiente way
- **Operating Systems** — System calls and architectures , and how OSs works
- **Cyber Security** — Practicing with CTFs and learning to read compiled programs through reverse engineering.

<p>
  <img src="https://skillicons.dev/icons?i=c,python,bash,linux&amp;theme=dark" alt="C, Python, Bash and Linux" height="46">
</p>

<details>
<summary><strong>Shell puzzle</strong> &nbsp; Why does this print <code>unset</code> in a default Bash session?</summary>

```bash
unset flag
printf 'ROJ{pipes}\n' | read -r flag
echo "${flag:-unset}"
```

Bash normally runs the last command in a pipeline in a subshell. The assignment disappears when that subshell exits. Process substitution lets the current shell run `read` instead.

```bash
read -r flag < <(printf 'ROJ{pipes}\n')
echo "$flag"  # ROJ{pipes}
```

</details>

---

Ask me about **penetration testing**, or [send me a puzzle](mailto:RojAltEsc@proton.me) that made you curious.
