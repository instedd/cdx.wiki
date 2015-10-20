To generate demo data you can use the playground and the templates in db/seeds/manifest_demo_templaye.


>Automatically generate demo data
To generate daily demo data set the environment variable 'USE_DEMO_DATA' = true.   locally in settings.yml set 'use_demo_data: true'


note: A useful command when stopping/starting to test locally is to clear the redis of jobs: 'redis-cli flushall'


>PLAYGROUND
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



>For the Fio device

sample data:

<DiagnosticTests>
  <DiagnosticTest id="12345678901234567890">
    <Patient>
      <Id>1234567890</Id>
      <Name>Jane Doe</Name>
      <Gender>Female</Gender>
      <Age>25</Age>
      <AgeUnit>years</AgeUnit>
      <PregnancyStatus>Not Pregnant</PregnancyStatus>
    </Patient>
    <SampleId>0987654321</SampleId>
    <Facility>Rural Clinic ABC</Facility>
    <TestDate>2015-05-18T12:34:56+05:00</TestDate>
    <Test type="RDT">
      <Code value="SD_MALPFPV_02_02" displayValue="SD Malaria P.f and P.v" />
      <Control qualitative="Valid" value="45.67" />
      <Assay code="HRPII" codingScheme="Fio" displayValue="P.f">
        <Result qualitative="Positive" value="23.45" />
      </Assay>
      <Assay code="pLDH" codingScheme="Fio" displayValue="P.v">
        <Result qualitative="Negative" value="0.0" />
      </Assay>
    </Test>
  </DiagnosticTest>
</DiagnosticTests>


use this:
<DiagnosticTests>
  <DiagnosticTest id="{general_id}">
    <Patient>
      <Id>{general_id}</Id>
      <Name>{system_user}</Name>
      <Gender>{gender_long}</Gender>
      <Age>{age}</Age>
      <AgeUnit>years</AgeUnit>
      <PregnancyStatus>Not Pregnant</PregnancyStatus>
    </Patient>
    <SampleId>{sample_id}</SampleId>
    <Facility>Rural Clinic {city}</Facility>
    <TestDate>{start_datetime}</TestDate>
    <Test type="RDT">
      <Code value="SD_MALPFPV_02_02" displayValue="SD Malaria P.f and P.v" />
      <Control qualitative="Valid" value="{decimal}" />
      <Assay code="HRPII" codingScheme="Fio" displayValue="P.f">
        <Result qualitative="Positive" value="{decimal}" />
      </Assay>
      <Assay code="pLDH" codingScheme="Fio" displayValue="P.v">
        <Result qualitative="Negative" value="0.0" />
      </Assay>
    </Test>
  </DiagnosticTest>
</DiagnosticTests>



----------
The current supported replace tags are <the goal is to make them as generic as possible to reduce the number of tags>:
{result}
{sample_id}
{general_id}
{system_user}
{end_datetime}, {start_datetime}
{event_id}
{test_type}
{city}
{gender}
{gender_long}
{race}
{ethnicity}
{age}
{decimal}