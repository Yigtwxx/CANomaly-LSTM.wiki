The attacker impersonates a legitimate ECU by sending forged CAN messages using valid or frequently observed CAN IDs.

Examples:

Fake brake command messages

Forged steering angle messages

Sending bogus BMS (battery) status frames

Impact:

Vehicle may accelerate, brake, or steer unexpectedly

Safety-critical ECUs can act on malicious commands

Detection relevance:
Spoofed messages often break the normal sequence and statistical patterns—easily caught by a reconstruction-error-based model.