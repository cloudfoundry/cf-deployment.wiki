# Environments

- environment state (i.e. bbl state, certs, IaaS service account creds) are all stored in [cloudfoundry/relint-envs](https://github.com/cloudfoundry/relint-envs/tree/master/environments/test).
- all the following environments are private and contain credentials

## CF

(Test)
  * hermione (experimental)
    * environment state: [environments/test/hermione](https://github.com/cloudfoundry/relint-envs/tree/master/environments/test/hermione)
    * Concourse: [infrastructure?group=experimental](https://release-integration.ci.cf-app.com/teams/main/pipelines/infrastructure?group=experimental)
    * Deployed on AWS
  * luna (fresh)
    * environment state: [environments/test/luna](https://github.com/cloudfoundry/relint-envs/tree/master/environments/test/luna)
    * Concourse: [infrastructure?group=fresh](https://release-integration.ci.cf-app.com/teams/main/pipelines/infrastructure?group=fresh)
  * trelawney (upgrade)
    * environment state: [environments/test/trelawney](https://github.com/cloudfoundry/relint-envs/tree/master/environments/test/trelawney) 
    * Concourse: [infrastructure?group=upgrade](https://release-integration.ci.cf-app.com/teams/main/pipelines/infrastructure?group=upgrade)
  * snitch (lite)
    * environment state: [environments/test/snitch](https://github.com/cloudfoundry/relint-envs/tree/master/environments/test/snitch) 
    * Concourse:  [infrastructure?group=lite](https://release-integration.ci.cf-app.com/teams/main/pipelines/infrastructure?group=lite)
  * bellatrix (stable)
    * environment state: [environments/test/bellatrix](https://github.com/cloudfoundry/relint-envs/tree/master/environments/test/bellatrix) 
    * Concourse: [infrastructure?group=stable](https://release-integration.ci.cf-app.com/teams/main/pipelines/infrastructure?group=stable)
    * runs on a timer; reports success and failure of CATS to [Honeycomb](https://ui.honeycomb.io/teams/cf-release-integration).
    * CI for Smoke Test: [github](https://github.com/cloudfoundry/cf-smoke-tests) | [Concourse](https://release-integration.ci.cf-app.com/teams/main/pipelines/cf-smoke-tests)
  * bbr
    * environment state: [environments/test/bbr](https://github.com/cloudfoundry/relint-envs/tree/master/environments/test/bbr) 
    * Concourse: [infrastructure?group=bbr](https://release-integration.ci.cf-app.com/teams/main/pipelines/infrastructure?group=bbr)
  * cats
    * environment state: [environments/test/cats](https://github.com/cloudfoundry/relint-envs/tree/master/environments/test/cats) 
    * Concourse: [infrastructure?group=cats](https://release-integration.ci.cf-app.com/teams/main/pipelines/infrastructure?group=cats)
  * greengrass (update-releases)
    * Concourse: [environments/test/greengrass](https://github.com/cloudfoundry/relint-envs/tree/master/environments/test/greengrass)

(PM)
  * acceptance
    * [github environment](https://github.com/cloudfoundry/relint-envs/tree/master/environments/pm/acceptance) 
    * [infrastructure pipeline](https://release-integration.ci.cf-app.com/teams/main/pipelines/acceptance)


(Dev)
  * maxime
    * [github environment](https://github.com/cloudfoundry/relint-envs/tree/master/environments/dev/maxime) 
    * [infrastructure pipeline](https://release-integration.ci.cf-app.com/teams/main/pipelines/infrastructure?group=dev)

## Pivotal

(pcf-deployment)
  * [baba-yaga-env](https://github.com/pivotal-cf/baba-yaga-env)
  * [castor-env](https://github.com/pivotal-cf/castor-env)
  * [fancy-feast-env](https://github.com/pivotal-cf/fancy-feast-env)
  * [friskies-env](https://github.com/pivotal-cf/friskies-env)
  * [meow-mix-env](https://github.com/pivotal-cf/meow-mix-env)
  * [vita-zu-env](https://github.com/pivotal-cf/vita-zu-env)
