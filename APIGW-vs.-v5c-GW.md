APIC v2018 provides two Gateway options for APIs, the v5-compatible `DataPower Gateway` aka `v5c` and the `DataPower API Gateway` aka `APIGW`.

The v5c GW is built on top of XSLT and GWS which are running on a DP MPGW:

![image](https://user-images.githubusercontent.com/6707904/53065794-36793880-349b-11e9-8cf8-228661794747.png)

The APIGW is a native DataPower service-level object, alongside MPGW, so API policies are natively implemented and run directly:

![image](https://user-images.githubusercontent.com/6707904/53065823-501a8000-349b-11e9-8a35-a581f0609457.png)
