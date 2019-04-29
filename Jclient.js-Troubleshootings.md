#Cross-Origin Request Blocked

Error: 

Cross-Origin Request Blocked: The Same Origin Policy disallows reading the remote resource at http://.../login.serv. (Reason: CORS request did not succeed).

Solution:

Configure the server allowing cross domain accessing. E.g. in tomcat 9.0 server.xml:

	<filter>
		<filter-name>CorsFilter</filter-name>
		<filter-class>org.apache.catalina.filters.CorsFilter</filter-class>
		<!-- These 2 parameter can be ignored for Tomcat 7.0 -->
		<init-param>
			<param-name>cors.allowed.origins</param-name>
			<param-value>*</param-value>
		</init-param>
		<init-param>
			<param-name>cors.exposed.headers</param-name>
			<param-value>Access-Control-Allow-Origin,Access-Control-Allow-Credentials</param-value>
		</init-param>
	</filter>
	<filter-mapping>
		<filter-name>CorsFilter</filter-name>
		<url-pattern>/*</url-pattern>
	</filter-mapping>

