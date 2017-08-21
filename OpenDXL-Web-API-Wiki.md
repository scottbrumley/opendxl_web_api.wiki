# Capabilities:
## FireEye
1.  Real-time FireEye to McAfee TIE file reputation updates
    * FireEye URL (http://opendxlapi:5000/tie/fireeye/setfile/your_token)
    * Instructions to configure FireEye (https://github.com/scottbrumley/opendxl_web_api/blob/master/docs/fireeye.md)
## Manual HTTP Access
1.  Manual HTTP file reputation change
    * http://127.0.0.1:5000/tie/setfile/?sha1=sha1_hash_for_file&token=your_auth_token
    * Parameters:
       * token - Security Token defined in opendxl_web_api.py as a static. Better practice to use a solution like Vault Hashicorp
       * sha1 (at least one) - The SHA1 hash of the file analyzed
       * sha256 (at least one) - The SHA256 hash of the file analyzed
       * md5 (at least one) - The MD5 hash of the file analyzed
       * filename (optional) - The file name of the file analyzed
       * comment (optional) - Comment to place in ePO
       * trustlevel - File reputation
          * known_trusted
          * most_likely_trusted
          * might_be_trusted
          * unknown
          * might_be_malicious
          * most_likely_malicious
          * known_malicious
          * not_set
2.  Manual HTTP file reputation query
    * http://127.0.0.1:5000/tie/getfile/?sha1=sha1_hash_for_file&token=your_auth_token
4.  HTTP API for setting and queuing file reputations from TIE for automations
## Run 
5.  Run as docker container
    * [Instructions for running in docker](https://github.com/scottbrumley/opendxl_web_api/blob/master/docs/dockerdeploy.md)
    * [Docker Hub](https://hub.docker.com/r/sbrumley/opendxl-webapi/)
6.  Run as a docker SWARM
    * [Instructions for running in docker swarm](https://github.com/scottbrumley/opendxl_web_api/blob/master/docs/dockerswarm.md)
## Develop
7.  Develop in Vagrant (creates a fully automated development environment)
    * Build Environment (use vssh.sh)
## Monitor
8.  Monitor Queues (still beta-ish)
    * URL is http://yourserver:5000/dxl