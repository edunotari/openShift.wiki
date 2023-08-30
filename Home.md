## Credentials
    https://192.168.42.150:8443/console<br>
    User:     developer<br>
    Password: developer<br>
<br>
    oc login -u system:admin<br>
<br>
## Access rest API Openshift:
$ minishift oc-env<br>
$ eval $(minishift oc-env)<br>
$ oc login -u system:admin<br>
$ curl -k https://192.168.42.150:8443/oapi/v1/projects    //verify access failure<br>
## oAPI
$ oc login -u developer -p developer<br>
Login successful.<br>
<br>
You have one project on this server: "myproject"<br>
<br>
Using project "myproject".<br>
[nock@nock ~]$ oc whoami<br>
developer<br>
[nock@nock ~]$ oc whoami -t<br>
umt_c2LU2xMhmU7GWghLdi5ZoAoqT5IvN_3waZINnEc<br>
[nock@nock ~]$ curl -k https://192.168.42.150:8443/oapi/v1/projects -H "Authorization: Bearer umt_c2LU2xMhmU7GWghLdi5ZoAoqT5IvN_3waZINnEc"<br>





