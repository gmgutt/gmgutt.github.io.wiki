# 2026.09.30
- `docker run --rm -v /Users/gmgutt/code/liquibase-project:/liquibase-project liquibase/liquibase liquibase init project --project-dir=/liquibase-project --format=xml`

# 2026.08.08
- https://www.scrum.org/resources/blog/whats-difference-between-product-manager-and-product-owner

# 2026.04.10
- https://kubernetes.io/docs/concepts/configuration/configmap/

# 2026.02.04
- https://docs.spring.io/spring-security/reference/servlet/test/mockmvc/authentication.html

# 2025.06.13
- https://github.com/java-json-tools/json-patch or https://github.com/flipkart-incubator/zjsonpatch

# 2025.04.13
- GitHub Actions starter workflows https://github.com/actions/starter-workflows/tree/main/deployments

# 2024.12.19
- https://community.snowflake.com/s/article/How-to-connect-Power-BI-Desktop-to-Snowflake-using-OKTA-SSO

# 2024.12.17
- https://dotnet.microsoft.com/en-us/campaigns/dotnet-for-java-developers

# 2024.09.03
- https://concourse-ci.org/pipelines.html
- testing "BOK": https://istqb-main-web-prod.s3.amazonaws.com/media/documents/ISTQB_CTFL_Syllabus-v4.0.pdf

# 2024.08.21
- hibernate.query.in_clause_parameter_padding https://docs.jboss.org/hibernate/orm/5.4/userguide/html_single/Hibernate_User_Guide.html#configurations-query

# 2024.06.08
- https://www.adp.com/spark/articles/2021/09/why-you-shouldnt-call-humans-resources.aspx

# 2024.02.19
- https://github.com/microsoftgraph/msgraph-sdk-dotnet/issues/1746
- https://docs.openrewrite.org

# 2023.01.23
- https://learn.microsoft.com/en-us/aspnet/core/fundamentals/middleware/?view=aspnetcore-8.0
- https://learn.microsoft.com/en-us/aspnet/core/fundamentals/url-rewriting?view=aspnetcore-8.0
- https://github.com/dotnet/AspNetCore.Docs/blob/main/aspnetcore/fundamentals/url-rewriting/samples/6.x/SampleApp/Program.cs

# 2024.01.15
- eicar test file: https://en.wikipedia.org/wiki/EICAR_test_file

# 2024.01.11
- https://learn.microsoft.com/en-us/azure/azure-sql/database/alerts-insights-configure-portal?view=azuresql

# 2023.12.05
- Power BI online force visual refresh
![image](https://github.com/gmgutt/gmgutt.github.io/assets/76543240/5a7aed35-044e-4a87-be49-c38e3bd4d017)

# 2023.11.20
- https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/verbatim

# 2023.11.03
- https://www.sqlskills.com/blogs/kimberly/when-did-sql-server-stop-putting-indexes-on-foreign-key-columns/

# 2023.10.17
- https://learn.microsoft.com/en-us/dotnet/core/project-sdk/msbuild-props#enforcecodestyleinbuild (can't make it do what I want)
- `<Target Name="Format" BeforeTargets="PreBuildEvent">
    <Exec Command="dotnet format --verbosity diagnostic" />
  </Target>`

# 2023.10.03
- Remember: dotnet doesn't inherently offer safety of a thread pool, can exhaust resources through async/await
- https://josef.codes/c-sharp-throttle-http-requests-concurrent/
- https://learn.microsoft.com/en-us/dotnet/api/system.threading.semaphoreslim?view=net-7.0

# 2023.07.24
- https://github.com/markhobson/docker-maven-chrome/
- https://github.com/cypress-io/cypress-docker-images/tree/master/browsers

# 2023.07.17
- https://learn.microsoft.com/en-us/ef/core/testing/testing-without-the-database

# 2023.07.10
- web application factory testing requires CreateHostBuilder in Program https://github.com/dotnet/aspnetcore/issues/40361
- dotnet webapi docs https://learn.microsoft.com/en-us/aspnet/core/fundamentals/apis?view=aspnetcore-6.0

# 2023.06.12
- asp.net enables entity framework logging https://learn.microsoft.com/en-us/ef/core/logging-events-diagnostics/#microsoftextensionslogging
  - don't need .LogTo()
- https://gingter.org/2018/07/26/how-to-mock-httpclient-in-your-net-c-unit-tests/
