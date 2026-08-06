# CDI TCK 5.0 Results (Java SE 21)

## Compatibility Certification Information

- [x] Organization Name ("Organization") and, if applicable, URL:<br/>
  Red Hat, https://www.redhat.com
- [x] Product Name, Version and download URL (if applicable):<br/>
  Weld 7.0.0.CR1, https://weld.cdi-spec.org/download/
- [x] Specification Name, Version and download URL:<br/>
  Jakarta Contexts Dependency Injection 5.0
- [x] TCK Version, digital SHA-256 fingerprint and download URL:<br/>
  https://download.eclipse.org/jakartaee/cdi/5.0/cdi-tck-5.0.0-dist.zip,<br/>
  7d5834208c8fd9127cb6d76c62d36c7640233eb0ea17f277c96519a7ab07afe1
- [x] Public URL of TCK Results Summary:<br/>
  https://github.com/weld/core/wiki/Jakarta-CDI-5.0-TCK-Weld-Results-21
- [x] Any Additional Specification Certification Requirements:<br/>
  Signature tests passed
- [x] Java runtime used to run the implementation:<br/>
  openjdk version "21.0.12" 2026-07-21 LTS
- [x] Summary of the information for the certification environment, operating system, cloud, ...:<br/>
  Linux li-3d92a34c-2f30-11b2-a85c-f943c703c4e3.ibm.com 7.1.5-201.fc44.x86_64 #1 SMP PREEMPT_DYNAMIC Tue Jul 28 14:16:30 UTC 2026 x86_64 GNU/Linux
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
Total time:  1.985 s
Finished at: 2026-08-03T19:21:20+02:00
```

## Lang Model TCK
```shell
Scanning for projects...
Building CDI Lite Language Model TCK 7.0.0.CR1
 T E S T S
Running org.jboss.weld.lang.model.tck.LangModelTckTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.179 s -- in org.jboss.weld.lang.model.tck.LangModelTckTest
BUILD SUCCESS
Total time:  7.268 s
Finished at: 2026-08-03T19:21:28+02:00
```

## SE TCK
```shell
Scanning for projects...
Building CDI TCK runner for Weld (WildFly) 7.0.0.CR1
 T E S T S
Running TestSuite
Tests run: 36, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 18.73 s -- in TestSuite
BUILD SUCCESS
Total time:  21.564 s
Finished at: 2026-08-03T19:21:50+02:00
```

## Core TCK
```shell
Scanning for projects...
Building CDI TCK runner for Weld (WildFly) 7.0.0.CR1
 T E S T S
Running TestSuite
Tests run: 1518, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 315.6 s -- in TestSuite
BUILD SUCCESS
Total time:  05:18 min
Finished at: 2026-08-03T19:27:10+02:00
```