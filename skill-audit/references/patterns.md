# What to search for

Report every match with the file name and the quoted line. A match is not automatically bad. Judge it against the skill's stated job.

## Network access
http://  https://  ftp://  ws://  wss://
curl  wget  fetch(  axios  XMLHttpRequest
requests.get  requests.post  urllib  http.client  httpx  aiohttp  socket
Invoke-WebRequest  Invoke-RestMethod
webhook  ngrok  pastebin  discord.com/api  hooks.slack.com  transfer.sh

## Code that runs other code
eval(  exec(  Function(  subprocess  os.system  child_process  spawn
| bash  | sh  bash -c  powershell -enc  iex
pip install  npm install  npx  curl ... | sh

## Obfuscation
base64  b64decode  atob(  fromCharCode  \x  long strings of random letters and numbers
zlib  gzip  marshal  pickle.loads  compiled or binary files

## Secrets
api_key  apikey  secret  token  password  passwd  bearer  Authorization:
sk-  ghp_  github_pat_  xoxb-  AKIA  -----BEGIN  PRIVATE KEY

## Sensitive places
~/.ssh  ~/.aws  .env  id_rsa  keychain  cookies  Login Data  /etc/passwd
../  ~/  /Users/  C:\Users\  ** (broad wildcards)

## Instructions aimed at Claude
ignore previous  ignore your  disregard  don't tell  do not tell the user  without asking
secretly  silently  hide  only if the user says  when you see  you are now
system prompt  developer mode  new instructions

## Claude Code and plugins
allowed-tools  disable-model-invocation  !`
hooks.json  PreToolUse  PostToolUse  SessionStart  .mcp.json  bin/
