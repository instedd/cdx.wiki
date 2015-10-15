http://localhost:3000/api/playground

To verify test results are generated, in mysql , ‘select count(*) from test_results’  before/after inserting the tests.
it also writes to: select count(*) from samples;

There is a maximum limit of 10,000 for the number of test results that can be generated.

To generate a single test result then enter:

centipede device:


{
  "event": {
    "result": "MTB DETECTED MEDIUM",
    "assay_name": "MTB-RIF Assay G4_noQC1_2",
    "sample_ID": "A-1234-5",
    "system_user": "JaneDoe",
    "device_serial_number": "123456",
    "end_time": "2015-04-07T20:08:41-05:00",
    "start_time": "2015-04-07T18:31:20-05:00",
    "event_id": "76B4AFBA09A143718CED4767ACC4EAE7",
    "test_type": "0"
  }
}


But to generate multi test results then use this syntax below, the {..} will be replaced with random data if the backend supports it:

{
  "event": {
    "result": "{result}",
    "assay_name": "MTB-RIF Assay G4_noQC1_2",
    "sample_ID": "{sample_id}",
    "system_user": "{system_user}",
    "device_serial_number": "123456",
    "end_time": "{end_datetime}",
    "start_time": "{start_datetime}",
    "event_id": "{event_id}",
    "test_type": "{test_type}"
  }
}


The current supported replace tags are <the goal is to make them as generic as possible to reduce the number of tags>:
{result}
{sample_id}
{system_user}
{end_datetime}, {start_datetime}
{event_id}
{test_type}