# Release Candidate

* [ ] Release git revision `REV`:
* [ ] All builds are available for `REV`
    * [ ] nix build pin `PIN`:
    * [ ] ghc-8.6.5 ubuntu-16.04 URL: 
    * [ ] ghc-8.6.5 ubunut-18.04 URL:

* [ ] Are config changes required?
    * [ ] Config changes are documented in the CHANGELOG.md
    * [ ] Config changes are incorporated in the minimal config and the complete config
    * [ ] Confirm the upgrade path for end users
        * [ ] no action needed
        * [ ] action desired
        * [ ] action required (breaking change)
    * [ ] provide cluster tools command for upgrading/downgrading configs during testing
    * [ ] Create PR for updating terraform templates
        * [ ] Add comment to PR for when it should be merged

* [ ] Grepped for KILLSWITCH and removed all outdated killswitch code.

# Documentation

* [ ] CHANGELOG.md is up to date
* [ ] README.md is up to date
* [ ] Other documentation is up to date

# Testing

## Build Test Suites

* [ ] All test suites and benchmark suites passed for all builds
   * [ ] chainweb-tests
   * [ ] slow-tests
   * [ ] benchmarks

* [ ] *If applicable:* confirm dates for transitions (validation rules, enabling of subsystems, kill switches)
* [ ] *If applicable:* kill switch for version is working
* [ ] *If applicable:* validation rules changes are working

## Devnet

* [ ] Release candidate `PIN` is deployed on `usCommonDevNodes`
    * [ ] No unexpected errors in Kibana
    * [ ] No unexpected performance regressions in Kibana
        * [ ] CPU
        * [ ] Memory
        * [ ] GC
        * [ ] Open file descriptors
        * [ ] Cut Queue
        * [ ] Pact validation and new block times
    * [ ] Try relevant configurations (e.g. mining coordination enabled/disabled)
    * [ ] Mining coordination with external miner works
 
* [ ] *If required:* bootstrap devnet with a sequence that tests compatibility with all relevant versions in 
     mainnet
     * [ ] bootstrap with rolling parts of the nodes to new versions at different block heights
     * [ ] at tx loads at the respective transitions
     * [ ] simulate dates for validation changes and kill switches in accordance with the rolled out versions.

* [ ] Old versions (that haven't yet been killed) can validate blocks from new version

* [ ] Move all of Devnet to `PIN`
    * [ ] add tx load
    * [ ] add external miners
    * [ ] check for errors
    * [ ] check for performance regressions
    * [ ] All test scenarios pass

## Mainnet

For *non-bootstrap* nodes:

* [ ] upgrade a few nodes *with mining coordination disabled* on mainnet to new bits
    * [ ] check for errors
    * [ ] check consensus
    * [ ] redo checks after a few hours

* [ ] Confirm that new version can validate the the mainnet history
    * [ ] start catchup from genesis
    * [ ] stop existing node for some time and restart with new version
    * [ ] start catchup from different places in history and run until all history got covered (with overlaps)
    * [ ] (TODO) validate old database with new db-validation tool (doesn't yet exist)

* [ ] Start node with mining coordination enabled
    * [ ] mining on that node works
    * [ ] blocks are valid and make it into the history

* [ ] Migrate bootstrap node with coordination enabled
    * [ ] update config as needed
    * [ ] no unexpected error in kibana
    * [ ] no unexpected performance regressions (see above)
    * [ ] `requestresponselog` index looks as expected
        * [ ] No unexpected non 2** statuses
        * [ ] distribution of `work`, `solved`, `updates` requests is as expected
        * [ ] blocks get integrated into the chain

* [ ] Move more bootstrap nodes to the new version

## Beta Release

* [ ] Announce beta release to beta testers
* [ ] Announce beta release to community

## Hard Forks

TODO

