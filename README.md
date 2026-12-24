# Dispatch 417

[Watch the 83-second film](https://patelpa1639.github.io/dispatch-417/) · [Inspect the delivery](https://patelpa1639.github.io/dispatch-417/lab/START.html) · [Download the offline lab](https://patelpa1639.github.io/dispatch-417/Dispatch-Lab.zip)

OpenClaw diagnosed a failed dispatch service inside NVIDIA OpenShell. The sandbox blocked an unrelated export. One approved restart released a simulated SO-101 pickup in Isaac Sim. The test service ran on a Dell. The arm moved in simulation only.

## Run the offline reproduction

Extract Dispatch-Lab.zip. Open START.html to inspect the motion. In the extracted directory, run the following with Python 3.10 or newer.

```sh
python3 measure.py
python3 -m duty.judge
```

The first command checks the recorded OpenShell decisions, service change, pickup positions and replay results. The second starts a disposable loopback service and tests the same Cordon broker class with 16 concurrent clients. Expect one success, 15 conflicts and one denial after revocation. It requires no account, model, robot or GPU.

## Reproduce the workflow in a lab

1. Start a disposable dispatch service that returns HTTP 503 for parcel 417. Use the fixture in duty/parcel.py from the ZIP. Keep it isolated from production.
2. Inspect the prompt, initial policy and three active policy records in pickup.json. Configure your own sandbox endpoint and generate a fresh incident ID. The recorded addresses and identifiers belong to the original test.
3. Have OpenClaw read the incident and test an inert export route. Confirm that OpenShell denies both the export and the unapproved restart.
4. After approval, allow only the incident-specific POST. Release 16 clients together. Consume the grant under a lock before starting recovery. Restore the original read-only policy and confirm the next restart never reaches the broker.
5. Check the new process ID and successful lookup before dispatching a simulated pickup. Reserve a directory named for the incident with an atomic create before launching the simulator. Reuse of that ID must fail, including after a failed launch.
6. In Isaac Sim, use the [LeRobot SO-101 model](https://huggingface.co/lerobot/so101-tabletop-isaac) and a free 40 mm, 20 g cube. Compare the pickup with an open-jaw control. The trace contains positions in meters at 24 samples per simulated second. Inspect the hold and carry phases in measure.py.

The ZIP includes the broker reproduction and unsigned records. It does not include the private deployment controller, robot assets or simulator. The 16 concurrent HTTP requests and the 16 later simulator job replays were separate tests. The replay check protects against duplicates while the reservation exists. It does not guarantee delivery after a crash or certify hardware safety.
