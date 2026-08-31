# CDI TCK 5.0 Results (Java SE 25)

## Compatibility Certification Information

- [x] Organization Name ("Organization") and, if applicable, URL:<br/>
  Red Hat, https://www.redhat.com
- [x] Product Name, Version and download URL (if applicable):<br/>
  Weld 7.0.0.CR1, https://weld.cdi-spec.org/download/
- [x] Specification Name, Version and download URL:<br/>
  Jakarta Contexts Dependency Injection 5.0
- [x] TCK Version, digital SHA-256 fingerprint and download URL:<br/>
  https://download.eclipse.org/jakartaee/cdi/5.0/cdi-tck-5.0.0-dist.zip,<br/>
  fe84c7ffc4634c25d8e8b2ea72a33098f22d6da1fbfa7c01a305742b1e2a40b4
- [x] Public URL of TCK Results Summary:<br/>
  https://github.com/weld/core/wiki/Jakarta-CDI-5.0-TCK-Weld-Results-25
- [x] Any Additional Specification Certification Requirements:<br/>
  Signature tests passed
- [x] Java runtime used to run the implementation:<br/>
  openjdk version "25.0.4" 2026-07-21 LTS
- [x] Summary of the information for the certification environment, operating system, cloud, ...:<br/>
  Linux li-3d92a34c-2f30-11b2-a85c-f943c703c4e3.ibm.com 7.1.10-200.fc44.x86_64 #1 SMP PREEMPT_DYNAMIC Sun Aug 23 16:15:11 UTC 2026 x86_64 GNU/Linux
- [x] By checking this box I acknowledge that the Organization I represent accepts the terms of the [EFTL](https://www.eclipse.org/legal/tck.php).
- [x] By checking this box I attest that all TCK requirements have been met, including any compatibility rules.

## Signature Test
```shell
Scanning for projects...
Building CDI API Signature Test 7.0.0.CR1
SignatureTest report
Base version: 1.0
Tested version: 7.0.0.CR1
Check mode: src [throws normalized]
Constant checking: on
/home/manovotn/GitRepo/core/sigtest/target/cdi-sig-report.txt: 0 failures in /home/manovotn/GitRepo/core/sigtest/target/cdi-api.sigfile
BUILD SUCCESS
Total time:  3.611 s
Finished at: 2026-08-31T15:42:42+02:00
```

## Lang Model TCK
```shell
Scanning for projects...
Building CDI Lite Language Model TCK 7.0.0.CR1
 T E S T S
Running org.jboss.weld.lang.model.tck.LangModelTckTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.367 s -- in org.jboss.weld.lang.model.tck.LangModelTckTest
BUILD SUCCESS
Total time:  12.098 s
Finished at: 2026-08-31T15:42:55+02:00
```

## SE TCK
```shell
Scanning for projects...
Building CDI TCK runner for Weld (WildFly) 7.0.0.CR1
 T E S T S
Running TestSuite
Tests run: 36, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 31.15 s -- in TestSuite
BUILD SUCCESS
Total time:  36.452 s
Finished at: 2026-08-31T15:43:33+02:00
```

## Core TCK
```shell
Scanning for projects...
Building CDI TCK runner for Weld (WildFly) 7.0.0.CR1
 T E S T S
Running TestSuite
Tests run: 1518, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 579.0 s -- in TestSuite
BUILD SUCCESS
Total time:  09:44 min
Finished at: 2026-08-31T15:53:19+02:00
```