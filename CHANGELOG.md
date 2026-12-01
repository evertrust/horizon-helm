# Changelog

## [2.0.12](https://github.com/evertrust/horizon-helm/compare/v2.0.22...v2.0.12) (2026-12-01)


### ⚠ BREAKING CHANGES

* horizon 2.8 support ([#155](https://github.com/evertrust/horizon-helm/issues/155))
* use the official mongodb image ([#148](https://github.com/evertrust/horizon-helm/issues/148))

### Features

* **0.5.10:** Support for topologySpreadConstraints ([4574310](https://github.com/evertrust/horizon-helm/commit/4574310d19e06035624be714876c645de824b1b0))
* **0.5.11:** Bumped chart version ([c609adc](https://github.com/evertrust/horizon-helm/commit/c609adcebf0f9ff73e4517b0583a5a0f0f682b7f))
* **0.5.11:** Support for specifying client certificate CAs ([469bb10](https://github.com/evertrust/horizon-helm/commit/469bb10c77e77b8d988d1fb1049e12602a57d08d))
* **0.5.3:** Configure SCEP compatibility mode ([4cc976a](https://github.com/evertrust/horizon-helm/commit/4cc976a5dec3d403a761c15aedaaad7867013499))
* **0.7.0:** Allow overriding imageRegistry globally ([770ca8c](https://github.com/evertrust/horizon-helm/commit/770ca8cb6e7a9252fab23a6342b6e2566a2635b4))
* **0.7.0:** Cluster bootstrapping now uses the Kubernetes API instead of a headless service ([036e748](https://github.com/evertrust/horizon-helm/commit/036e7486cd5ca28ee37ad63425822261422b3048))
* **0.7.0:** Make the pod's DNS settings configurable ([f4af3c5](https://github.com/evertrust/horizon-helm/commit/f4af3c540d1f1bb24924ec72ccae1d1d456803b2))
* **0.7.0:** Migrate to the new configuration framework using environment variables ([c5961ea](https://github.com/evertrust/horizon-helm/commit/c5961ead343e23739b8cf187a0f0663244b6d700))
* **0.7.0:** Take advantage of the bootstraping feature bundled in Horizon ([63db778](https://github.com/evertrust/horizon-helm/commit/63db7789f349ee0034532ca0469f633cc3ee101b))
* **0.8.6:** Connection between pods by IP ([1ab8d2b](https://github.com/evertrust/horizon-helm/commit/1ab8d2b415cb6aba191724c13d5733bab1544f8d))
* add flavored images ([#149](https://github.com/evertrust/horizon-helm/issues/149)) ([14754c1](https://github.com/evertrust/horizon-helm/commit/14754c18256291dd48c2b67f8fcebe510e7b6818))
* add json event logger by default ([#98](https://github.com/evertrust/horizon-helm/issues/98)) ([a4bf147](https://github.com/evertrust/horizon-helm/commit/a4bf147fb15a96de1b0000c844e8ec4573d00212))
* add service account support ([#95](https://github.com/evertrust/horizon-helm/issues/95)) ([aab6629](https://github.com/evertrust/horizon-helm/commit/aab6629cdeaee18847ca1b0500337455554ecb02))
* **analytics:** enhance analytics persistency with statefuleset ([#84](https://github.com/evertrust/horizon-helm/issues/84)) ([efd2087](https://github.com/evertrust/horizon-helm/commit/efd208784291cb0fc7eead94d591aa7ee6d19d6b))
* **analytics:** support analytics ([d575ed0](https://github.com/evertrust/horizon-helm/commit/d575ed08028431c8ed839e86df4e218a4851733e))
* **backup:** add backup support ([#26](https://github.com/evertrust/horizon-helm/issues/26)) ([115b1ba](https://github.com/evertrust/horizon-helm/commit/115b1ba6f6e05c97a1079eb5c3eb621ec2c03dc9))
* **backup:** support affinity ([#137](https://github.com/evertrust/horizon-helm/issues/137)) ([871734d](https://github.com/evertrust/horizon-helm/commit/871734d23e2967e0ffc936b1af36f7c63799562b))
* **extraObjects:** support creation of extra manifests via values ([#5](https://github.com/evertrust/horizon-helm/issues/5)) ([ecfef59](https://github.com/evertrust/horizon-helm/commit/ecfef599a6888af2dd27bebf4f15367628f501bd))
* **healthcheck:** update readiness and liveness probs ([#48](https://github.com/evertrust/horizon-helm/issues/48)) ([cccf28e](https://github.com/evertrust/horizon-helm/commit/cccf28e6a9a52bcb6977c73d0af0fac716a856c9))
* horizon 2.8 support ([#155](https://github.com/evertrust/horizon-helm/issues/155)) ([3020759](https://github.com/evertrust/horizon-helm/commit/302075953b06a745b51495ed4f32f13a0fc3d3d3))
* **ingress:** remove app-root redirect ([#69](https://github.com/evertrust/horizon-helm/issues/69)) ([47fde1b](https://github.com/evertrust/horizon-helm/commit/47fde1be76346770b96faab6d2bdcd70e3e79196))
* **intialAdminHashPassword:** support ([#15](https://github.com/evertrust/horizon-helm/issues/15)) ([1765372](https://github.com/evertrust/horizon-helm/commit/17653725c401fa02b43c4b9718977fc658bc73bc))
* **leases:** switch to native kubernetes leases ([bca9198](https://github.com/evertrust/horizon-helm/commit/bca9198383c6546effa03e3debcbb0af27590ea6))
* **metrics:** enable horizon advanced metrics ([#62](https://github.com/evertrust/horizon-helm/issues/62)) ([d4aebf3](https://github.com/evertrust/horizon-helm/commit/d4aebf3687b12eab9ce8ef2f5d99760f60f4c9e1))
* **metrics:** support metrics configuration ([#24](https://github.com/evertrust/horizon-helm/issues/24)) ([6f269ed](https://github.com/evertrust/horizon-helm/commit/6f269ed67e230a84c19e800692e5db4934dbbbd7))
* migrate from akka lease to pekko lease ([#7](https://github.com/evertrust/horizon-helm/issues/7)) ([20665dd](https://github.com/evertrust/horizon-helm/commit/20665ddfd825f6723764ffe9058383bc0c7b8dc4))
* **rbac:** ability to disable rbac creation ([#66](https://github.com/evertrust/horizon-helm/issues/66)) ([0516f04](https://github.com/evertrust/horizon-helm/commit/0516f0492134ea18c4b5f1bfec87d34274f322ff))
* support tolerations and nodeSelector for backup and upgrade jobs ([#111](https://github.com/evertrust/horizon-helm/issues/111)) ([b399719](https://github.com/evertrust/horizon-helm/commit/b399719fc3e6e8263df381c3aa92fed82f1df49e))
* use the official mongodb image ([#148](https://github.com/evertrust/horizon-helm/issues/148)) ([764d8f1](https://github.com/evertrust/horizon-helm/commit/764d8f1a66eb4955b6ed93013564a451454c446f))


### Bug Fixes

* **0.5.12:** Fixed clientCertificateCASecrets application ([8994164](https://github.com/evertrust/horizon-helm/commit/89941646a4a75d2a25a63408b6da3bed24f01555))
* **0.6.1:** Override selectors used to bootstrap a cluster ([0e26c5b](https://github.com/evertrust/horizon-helm/commit/0e26c5bc307ea100e91e9c494c1ca16a9e06e1e8))
* **0.7.0:** CI pipline optimization ([5c68b27](https://github.com/evertrust/horizon-helm/commit/5c68b27552a3680638bb5276c5c24c90797daa25))
* **0.7.0:** Don't use clientCertificateHeader if not specified in values ([6905f7b](https://github.com/evertrust/horizon-helm/commit/6905f7b6c3f845d254cda3f81f58bfce304f4c8e))
* **0.8.0:** Restored the allowedHosts feature ([ba39442](https://github.com/evertrust/horizon-helm/commit/ba394422e91dc8270b07dafeaaf7c947259e8cbb))
* **0.8.6:** Fixed loggers that weren't taken into account ([049c6c2](https://github.com/evertrust/horizon-helm/commit/049c6c26bc511090b00e66299c9decdf076a1145))
* **0.9.1:** removed reference to non-existant traefik middleware ([62f95ba](https://github.com/evertrust/horizon-helm/commit/62f95baa03d0c2d97e187c9d8198f080b00f845d))
* add Gateway API HTTPRoute support (backport of [#216](https://github.com/evertrust/horizon-helm/issues/216)) ([#345](https://github.com/evertrust/horizon-helm/issues/345)) ([c17bcfb](https://github.com/evertrust/horizon-helm/commit/c17bcfbac4ebfe549aa094ab3f09d095a48412b0))
* add internal config injector ([#106](https://github.com/evertrust/horizon-helm/issues/106)) ([e71b2d5](https://github.com/evertrust/horizon-helm/commit/e71b2d577f337ca67e27444dd8b2d349268c6aa8))
* allow mounting volumes on the temporary database ([#180](https://github.com/evertrust/horizon-helm/issues/180)) ([887a494](https://github.com/evertrust/horizon-helm/commit/887a494d8ba8b1392f26cfbc3c724aeab4e9feb5))
* application.conf newline template ([#100](https://github.com/evertrust/horizon-helm/issues/100)) ([8ca8131](https://github.com/evertrust/horizon-helm/commit/8ca813152b1a163eee1d5e92b91e4db754dc5a53))
* backup command ([c955a6c](https://github.com/evertrust/horizon-helm/commit/c955a6c95c01901d96c702e2999bcff15ba63fac))
* **backup:** add toolbox exec path ([f2e7861](https://github.com/evertrust/horizon-helm/commit/f2e7861acb4a29e879e80ba5c723f2341c76c761))
* **backup:** propagate labels and annotation to jolsb and job's pod ([#86](https://github.com/evertrust/horizon-helm/issues/86)) ([2308ad5](https://github.com/evertrust/horizon-helm/commit/2308ad50d9d2e9a51f9b5e1c1d9315f030ab7d88))
* **backup:** remove global registry override for backup image ([09fdfa2](https://github.com/evertrust/horizon-helm/commit/09fdfa287550f6735db9f78736f90ba4405e9631))
* **backup:** set restartPolicy to Never for job ([c28e71f](https://github.com/evertrust/horizon-helm/commit/c28e71f8dcfa8ea88559e343592be45a126ad4cb))
* **backup:** use args instead of command for backup ([2bb7d37](https://github.com/evertrust/horizon-helm/commit/2bb7d37d77a8afdf8556b8f15ead035ed076bedc))
* bump backup toolbox ([#153](https://github.com/evertrust/horizon-helm/issues/153)) ([d3cbde7](https://github.com/evertrust/horizon-helm/commit/d3cbde7a12f19c8f8953b6975cfcb6b4b5ca48f8))
* bump horizon 2.6.3 ([#11](https://github.com/evertrust/horizon-helm/issues/11)) ([4aceef1](https://github.com/evertrust/horizon-helm/commit/4aceef13ceacabbd00b73a381a614f269b7d9b68))
* bump horizon 2.6.4 ([#13](https://github.com/evertrust/horizon-helm/issues/13)) ([7e7be0f](https://github.com/evertrust/horizon-helm/commit/7e7be0fef8d41f0591583a91273b81619e967d0a))
* bump horizon 2.6.5 ([#17](https://github.com/evertrust/horizon-helm/issues/17)) ([2935eb4](https://github.com/evertrust/horizon-helm/commit/2935eb49b945b0568ffa0a9874ddb2abbfc46e32))
* bump horizon 2.6.6 ([#18](https://github.com/evertrust/horizon-helm/issues/18)) ([7999219](https://github.com/evertrust/horizon-helm/commit/79992190c18d346dd71a6cce823fbd604ad1558a))
* bump horizon 2.6.7 ([#20](https://github.com/evertrust/horizon-helm/issues/20)) ([9adacf1](https://github.com/evertrust/horizon-helm/commit/9adacf11eff13c659fac81cf03474591d4c38bad))
* bump horizon 2.6.8 ([#22](https://github.com/evertrust/horizon-helm/issues/22)) ([3160cf3](https://github.com/evertrust/horizon-helm/commit/3160cf35f421a7f4f8a881ae13f9bd16dff84c58))
* bump horizon 2.6.9 ([#41](https://github.com/evertrust/horizon-helm/issues/41)) ([0e4d7cd](https://github.com/evertrust/horizon-helm/commit/0e4d7cd6848ed43005ea38abcbe3bb775fdaf4c7))
* bump horizon 2.7.0 ([#52](https://github.com/evertrust/horizon-helm/issues/52)) ([04df269](https://github.com/evertrust/horizon-helm/commit/04df2697986cc2b9b71adfd420e3f12b656dd7c6))
* bump horizon 2.7.1 ([#64](https://github.com/evertrust/horizon-helm/issues/64)) ([c6817d2](https://github.com/evertrust/horizon-helm/commit/c6817d2e304ec2b10f8483de0f3949a6c9048ce2))
* bump horizon 2.7.10 ([#134](https://github.com/evertrust/horizon-helm/issues/134)) ([5932068](https://github.com/evertrust/horizon-helm/commit/5932068fe93c665dffc03f84b663ae034c18291d))
* bump horizon 2.7.11 ([#139](https://github.com/evertrust/horizon-helm/issues/139)) ([91e1e07](https://github.com/evertrust/horizon-helm/commit/91e1e07e6ef1fe553331a7c60dcfdddd0629eebe))
* bump horizon 2.7.12 ([#162](https://github.com/evertrust/horizon-helm/issues/162)) ([b344a5d](https://github.com/evertrust/horizon-helm/commit/b344a5d347654f224fae0d2094efdac207593b47))
* bump horizon 2.7.13 ([#166](https://github.com/evertrust/horizon-helm/issues/166)) ([beeea7d](https://github.com/evertrust/horizon-helm/commit/beeea7d10848365dab82a05dd35ecdf17a5747c6))
* bump horizon 2.7.14 ([#170](https://github.com/evertrust/horizon-helm/issues/170)) ([b793ee6](https://github.com/evertrust/horizon-helm/commit/b793ee61a2106c87587109a282012bbf060315d6))
* bump horizon 2.7.2 ([#71](https://github.com/evertrust/horizon-helm/issues/71)) ([02711c6](https://github.com/evertrust/horizon-helm/commit/02711c6174c8ac08b6079f1b595d875af9d08512))
* bump horizon 2.7.3 ([#73](https://github.com/evertrust/horizon-helm/issues/73)) ([8337531](https://github.com/evertrust/horizon-helm/commit/83375319aa2b597bd97ea63b907c1c83d8060aec))
* bump horizon 2.7.4 ([#82](https://github.com/evertrust/horizon-helm/issues/82)) ([1f49d07](https://github.com/evertrust/horizon-helm/commit/1f49d076714f726cb0e31bcd303c4a4d67179d02))
* bump horizon 2.7.5 ([#94](https://github.com/evertrust/horizon-helm/issues/94)) ([1b84794](https://github.com/evertrust/horizon-helm/commit/1b84794dc9e791726fc90f46c2ee413f628fc38c))
* bump horizon 2.7.6 ([#103](https://github.com/evertrust/horizon-helm/issues/103)) ([382090b](https://github.com/evertrust/horizon-helm/commit/382090b3e85aa7cb8e9c098dc2e7bb8582faa6ae))
* bump horizon 2.7.7 ([#112](https://github.com/evertrust/horizon-helm/issues/112)) ([fcbd054](https://github.com/evertrust/horizon-helm/commit/fcbd054f9665e3ef50cd2f3739a21508a047b221))
* bump horizon 2.7.9 ([#120](https://github.com/evertrust/horizon-helm/issues/120)) ([591c049](https://github.com/evertrust/horizon-helm/commit/591c0498b2b86e6d2769534f8aa300c5bfe4164b))
* bump horizon 2.8.1 ([#189](https://github.com/evertrust/horizon-helm/issues/189)) ([8019cde](https://github.com/evertrust/horizon-helm/commit/8019cdeb9cb227284406133a2f6943458aa4ae96))
* bump horizon to 2.6.1 ([#8](https://github.com/evertrust/horizon-helm/issues/8)) ([05fa5ae](https://github.com/evertrust/horizon-helm/commit/05fa5aee4b9f25497a9780a51edeb6eccf72c4fe))
* bump horizon to 2.8.10 and horizon migration to 1.22.0 ([#255](https://github.com/evertrust/horizon-helm/issues/255)) ([d5ea750](https://github.com/evertrust/horizon-helm/commit/d5ea7507d3e498a5cd08434e8369382e15bde5a2))
* bump horizon to 2.8.11 and horizon-migration to 1.28.0 ([#271](https://github.com/evertrust/horizon-helm/issues/271)) ([8726d27](https://github.com/evertrust/horizon-helm/commit/8726d27f10455f48ba8545b02617ac3160d384c9))
* bump horizon to 2.8.12 and horizon-migration to 1.37.0 ([#298](https://github.com/evertrust/horizon-helm/issues/298)) ([d31ca90](https://github.com/evertrust/horizon-helm/commit/d31ca905e6b3e84f83e059984f32ec5d1dc6a622))
* bump horizon to 2.8.13 and horizon-migration to 1.41.0 ([#312](https://github.com/evertrust/horizon-helm/issues/312)) ([2e50b42](https://github.com/evertrust/horizon-helm/commit/2e50b428ff4a6abaf39ada21102e82d7e6fa7419))
* bump horizon to 2.8.14 and horizon-migration to 1.47.0 ([#336](https://github.com/evertrust/horizon-helm/issues/336)) ([dded617](https://github.com/evertrust/horizon-helm/commit/dded617b2f731dda52ca466c6a59a86223c266dd))
* bump horizon to 2.8.2 and horizon-migration to 1.8.0 ([#199](https://github.com/evertrust/horizon-helm/issues/199)) ([126f2d6](https://github.com/evertrust/horizon-helm/commit/126f2d69d147ac5d06774393edb05af6b10cb939))
* bump horizon to 2.8.3 and horizon-migration to 1.10.0 ([#205](https://github.com/evertrust/horizon-helm/issues/205)) ([380c7cd](https://github.com/evertrust/horizon-helm/commit/380c7cdc4d0df97334a55234417a420868e49db2))
* Bump horizon to 2.8.4 ([#210](https://github.com/evertrust/horizon-helm/issues/210)) ([3f148ac](https://github.com/evertrust/horizon-helm/commit/3f148ace02a7b18367000abad0498e61ee455b17))
* Bump horizon to 2.8.5 and horizon migration to 1.14.0 ([#219](https://github.com/evertrust/horizon-helm/issues/219)) ([562f22b](https://github.com/evertrust/horizon-helm/commit/562f22b8865a0c2e0b50e208a7e9a97a8f54ca1a))
* Bump horizon to 2.8.6 and horizon migration to 1.15.0 ([#223](https://github.com/evertrust/horizon-helm/issues/223)) ([00d4870](https://github.com/evertrust/horizon-helm/commit/00d4870182ce2cbad6e77aac14994f78f8415ea0))
* bump horizon to 2.8.7 and horizon migration to 1.17.0 ([#234](https://github.com/evertrust/horizon-helm/issues/234)) ([268e482](https://github.com/evertrust/horizon-helm/commit/268e4826200a7f5224f1bc3c9583a95251543cb7))
* bump horizon to 2.8.8 and horizon migration to 1.18.0 ([#238](https://github.com/evertrust/horizon-helm/issues/238)) ([6329a1d](https://github.com/evertrust/horizon-helm/commit/6329a1dd29e39c11d0ee9592e2f6e1a3720a316f))
* bump horizon to 2.8.9 and horizon migration to 1.21.0 ([#251](https://github.com/evertrust/horizon-helm/issues/251)) ([42961ad](https://github.com/evertrust/horizon-helm/commit/42961ad4da3f66eeb3dfc026d9d4818c3993ce0c))
* bump horizon-migration to 1.9.0 ([#201](https://github.com/evertrust/horizon-helm/issues/201)) ([1c0bceb](https://github.com/evertrust/horizon-helm/commit/1c0bceb47168f5490fc7c46c346beba417481249))
* bump toolbox to 1.1.0 ([#353](https://github.com/evertrust/horizon-helm/issues/353)) ([d9113b6](https://github.com/evertrust/horizon-helm/commit/d9113b6ca184d4d40a12bc3ae84c84646df11f10))
* bump toolbox version ([f6992a3](https://github.com/evertrust/horizon-helm/commit/f6992a34f334001f2c2d963b016bc70fca2f52ac))
* **ci:** use release-please ([bae07f3](https://github.com/evertrust/horizon-helm/commit/bae07f3e91b3b70fd10fb534831a8317aa76ee3b))
* create rbac when an external service account is used ([#101](https://github.com/evertrust/horizon-helm/issues/101)) ([51fa4ee](https://github.com/evertrust/horizon-helm/commit/51fa4ee2220940cd57fb0b18472c9f5fce58da10))
* cronJob name lenght ([#35](https://github.com/evertrust/horizon-helm/issues/35)) ([a659ada](https://github.com/evertrust/horizon-helm/commit/a659ada609811252fd98505ebea22b2e30200407))
* disable metrics for span processing ([#92](https://github.com/evertrust/horizon-helm/issues/92)) ([4fc49b3](https://github.com/evertrust/horizon-helm/commit/4fc49b3d82a33ac7da6e5bc93784b5ae8d7ddee5))
* fix rendering when smtp types are not strings ([#80](https://github.com/evertrust/horizon-helm/issues/80)) ([5955d05](https://github.com/evertrust/horizon-helm/commit/5955d05a7f5490ce7ea3e64a9a14db9dd0aa712c))
* horizon bump to 2.6.2 ([#9](https://github.com/evertrust/horizon-helm/issues/9)) ([798131e](https://github.com/evertrust/horizon-helm/commit/798131eaecc209213b3e772bba823bf1845ec35e))
* horizon-migration to 1.11.0 ([#206](https://github.com/evertrust/horizon-helm/issues/206)) ([548c1c5](https://github.com/evertrust/horizon-helm/commit/548c1c507a3abdeaf809bfe81b4482ce57acd439))
* **hpa:** support StatefulSet target ref ([#108](https://github.com/evertrust/horizon-helm/issues/108)) ([b9956bc](https://github.com/evertrust/horizon-helm/commit/b9956bc6fb4f3475ebdd67e1557f23d5ee2f3686))
* mongodb deployment securityContext indentation ([#152](https://github.com/evertrust/horizon-helm/issues/152)) ([11404ec](https://github.com/evertrust/horizon-helm/commit/11404ec3d087d4b70f0199e555f9f7dae0ed1d1d))
* non string env values ([#118](https://github.com/evertrust/horizon-helm/issues/118)) ([5ffe5b0](https://github.com/evertrust/horizon-helm/commit/5ffe5b0f8f48fcf93addc5ca13326a54422031aa))
* properly render multiline extra config ([#122](https://github.com/evertrust/horizon-helm/issues/122)) ([a7d9012](https://github.com/evertrust/horizon-helm/commit/a7d9012cbe2bd3b1e3de8d20f9dd5a980fe4781d))
* **rbac:** move end template condition to the end of file ([#67](https://github.com/evertrust/horizon-helm/issues/67)) ([ee96d75](https://github.com/evertrust/horizon-helm/commit/ee96d75d50d3ea20f1819ad066c212758893ec1c))
* Remove the serialize-messages = on form the pekko.conf ([#203](https://github.com/evertrust/horizon-helm/issues/203)) ([91c6da2](https://github.com/evertrust/horizon-helm/commit/91c6da25d454a4bd068675402b8b55f437502a50))
* removed default event expiration ttl ([ecaa689](https://github.com/evertrust/horizon-helm/commit/ecaa689dfdd30a4f82d327bf02ef53d5f54d3bd2))
* security context rollback ([#37](https://github.com/evertrust/horizon-helm/issues/37)) ([c247ac8](https://github.com/evertrust/horizon-helm/commit/c247ac8e2fadd8dea35b878188f8cf2af09a6211))
* set resource limit/request and security context for upgrade/back… ([#33](https://github.com/evertrust/horizon-helm/issues/33)) ([cfe4082](https://github.com/evertrust/horizon-helm/commit/cfe4082b447c10621e3073ee5c1258c2af81a224))
* skip injecting smtp env when empty ([#78](https://github.com/evertrust/horizon-helm/issues/78)) ([e177408](https://github.com/evertrust/horizon-helm/commit/e1774082bccdb4c27d0239bf0727f19fd8fb4ef8))
* statefulset clustering fix ([#114](https://github.com/evertrust/horizon-helm/issues/114)) ([5c32031](https://github.com/evertrust/horizon-helm/commit/5c320311dce33bf87fc20773f7c85fdbb14739c0))
* statefulset strategy ([#105](https://github.com/evertrust/horizon-helm/issues/105)) ([1fe76d3](https://github.com/evertrust/horizon-helm/commit/1fe76d31771034793f17441f6cbbc4162f78fd98))
* toolbox bump to 0.3.0 ([#39](https://github.com/evertrust/horizon-helm/issues/39)) ([228feaf](https://github.com/evertrust/horizon-helm/commit/228feaf7218f2874b300e55379d0ce0fc74a1362))
* **typo:** persistence ([#88](https://github.com/evertrust/horizon-helm/issues/88)) ([572ab80](https://github.com/evertrust/horizon-helm/commit/572ab80d5fb8c81a55c5ce70443fa77f6de00b22))
* update repository URLs to use OCI format ([#97](https://github.com/evertrust/horizon-helm/issues/97)) ([ddd1f9d](https://github.com/evertrust/horizon-helm/commit/ddd1f9da6989f2d38fbe280d2b25d0aa4c2324aa))
* **upgrade:** bump to 1.0.1 ([#178](https://github.com/evertrust/horizon-helm/issues/178)) ([2354306](https://github.com/evertrust/horizon-helm/commit/23543067b3ce92abdc1e53db6c78106842d487f0))
* **upgrade:** propagate labels ([#135](https://github.com/evertrust/horizon-helm/issues/135)) ([6c4c9ab](https://github.com/evertrust/horizon-helm/commit/6c4c9aba8530a8873239939f02dd7a8b0cf87d9a))
* **upgrade:** renderPullSecrets level and indentation ([#129](https://github.com/evertrust/horizon-helm/issues/129)) ([06fb72e](https://github.com/evertrust/horizon-helm/commit/06fb72eac36416e369de0797dae3843516a866c0))
* **upgrade:** script hotfix to r1 ([#49](https://github.com/evertrust/horizon-helm/issues/49)) ([5fe06b8](https://github.com/evertrust/horizon-helm/commit/5fe06b877351d20f303143687f1c5343ea7e38ba))


### Miscellaneous Chores

* release 2.0.12 ([d94ee87](https://github.com/evertrust/horizon-helm/commit/d94ee871aeae6f7bc33b3a240d7db910d52726de))

## [2.0.22](https://github.com/evertrust/horizon-helm/compare/v2.0.21...v2.0.22) (2026-11-23)


### Bug Fixes

* add Gateway API HTTPRoute support (backport of [#216](https://github.com/evertrust/horizon-helm/issues/216)) ([#345](https://github.com/evertrust/horizon-helm/issues/345)) ([c17bcfb](https://github.com/evertrust/horizon-helm/commit/c17bcfbac4ebfe549aa094ab3f09d095a48412b0))

## [2.0.21](https://github.com/evertrust/horizon-helm/compare/v2.0.20...v2.0.21) (2026-11-18)


### Bug Fixes

* bump horizon to 2.8.14 and horizon-migration to 1.47.0 ([#336](https://github.com/evertrust/horizon-helm/issues/336)) ([dded617](https://github.com/evertrust/horizon-helm/commit/dded617b2f731dda52ca466c6a59a86223c266dd))

## [2.0.20](https://github.com/evertrust/horizon-helm/compare/v2.0.19...v2.0.20) (2026-10-27)


### Bug Fixes

* bump horizon to 2.8.13 and horizon-migration to 1.41.0 ([#312](https://github.com/evertrust/horizon-helm/issues/312)) ([2e50b42](https://github.com/evertrust/horizon-helm/commit/2e50b428ff4a6abaf39ada21102e82d7e6fa7419))

## [2.0.19](https://github.com/evertrust/horizon-helm/compare/v2.0.18...v2.0.19) (2026-10-07)


### Bug Fixes

* bump horizon to 2.8.12 and horizon-migration to 1.37.0 ([#298](https://github.com/evertrust/horizon-helm/issues/298)) ([d31ca90](https://github.com/evertrust/horizon-helm/commit/d31ca905e6b3e84f83e059984f32ec5d1dc6a622))

## [2.0.18](https://github.com/evertrust/horizon-helm/compare/v2.0.17...v2.0.18) (2026-08-05)


### Bug Fixes

* bump horizon to 2.8.11 and horizon-migration to 1.28.0 ([#271](https://github.com/evertrust/horizon-helm/issues/271)) ([8726d27](https://github.com/evertrust/horizon-helm/commit/8726d27f10455f48ba8545b02617ac3160d384c9))

## [2.0.17](https://github.com/evertrust/horizon-helm/compare/v2.0.16...v2.0.17) (2026-07-06)


### Bug Fixes

* bump horizon to 2.8.10 and horizon migration to 1.22.0 ([#255](https://github.com/evertrust/horizon-helm/issues/255)) ([d5ea750](https://github.com/evertrust/horizon-helm/commit/d5ea7507d3e498a5cd08434e8369382e15bde5a2))

## [2.0.16](https://github.com/evertrust/horizon-helm/compare/v2.0.15...v2.0.16) (2026-06-25)


### Bug Fixes

* bump horizon to 2.8.9 and horizon migration to 1.21.0 ([#251](https://github.com/evertrust/horizon-helm/issues/251)) ([42961ad](https://github.com/evertrust/horizon-helm/commit/42961ad4da3f66eeb3dfc026d9d4818c3993ce0c))

## [2.0.15](https://github.com/evertrust/horizon-helm/compare/v2.0.14...v2.0.15) (2026-06-10)


### Bug Fixes

* bump horizon to 2.8.8 and horizon migration to 1.18.0 ([#238](https://github.com/evertrust/horizon-helm/issues/238)) ([6329a1d](https://github.com/evertrust/horizon-helm/commit/6329a1dd29e39c11d0ee9592e2f6e1a3720a316f))

## [2.0.14](https://github.com/evertrust/horizon-helm/compare/v2.0.13...v2.0.14) (2026-05-13)


### Bug Fixes

* bump horizon to 2.8.7 and horizon migration to 1.17.0 ([#234](https://github.com/evertrust/horizon-helm/issues/234)) ([268e482](https://github.com/evertrust/horizon-helm/commit/268e4826200a7f5224f1bc3c9583a95251543cb7))

## [2.0.13](https://github.com/evertrust/horizon-helm/compare/v2.0.12...v2.0.13) (2026-04-24)


### Bug Fixes

* Bump horizon to 2.8.6 and horizon migration to 1.15.0 ([#223](https://github.com/evertrust/horizon-helm/issues/223)) ([00d4870](https://github.com/evertrust/horizon-helm/commit/00d4870182ce2cbad6e77aac14994f78f8415ea0))

## [2.0.12](https://github.com/evertrust/horizon-helm/compare/v2.0.8...v2.0.12) (2026-04-01)


### Bug Fixes

* Bump horizon to 2.8.5 and horizon migration to 1.14.0 ([#219](https://github.com/evertrust/horizon-helm/issues/219)) ([562f22b](https://github.com/evertrust/horizon-helm/commit/562f22b8865a0c2e0b50e208a7e9a97a8f54ca1a))


### Miscellaneous Chores

* release 2.0.12 ([d94ee87](https://github.com/evertrust/horizon-helm/commit/d94ee871aeae6f7bc33b3a240d7db910d52726de))

## [2.0.8](https://github.com/evertrust/horizon-helm/compare/v2.0.7...v2.0.8) (2026-03-16)


### Bug Fixes

* Bump horizon to 2.8.4 ([#210](https://github.com/evertrust/horizon-helm/issues/210)) ([3f148ac](https://github.com/evertrust/horizon-helm/commit/3f148ace02a7b18367000abad0498e61ee455b17))

## [2.0.7](https://github.com/evertrust/horizon-helm/compare/v2.0.6...v2.0.7) (2026-02-25)


### Bug Fixes

* horizon-migration to 1.11.0 ([#206](https://github.com/evertrust/horizon-helm/issues/206)) ([548c1c5](https://github.com/evertrust/horizon-helm/commit/548c1c507a3abdeaf809bfe81b4482ce57acd439))

## [2.0.6](https://github.com/evertrust/horizon-helm/compare/v2.0.5...v2.0.6) (2026-02-25)


### Bug Fixes

* bump horizon to 2.8.3 and horizon-migration to 1.10.0 ([#205](https://github.com/evertrust/horizon-helm/issues/205)) ([380c7cd](https://github.com/evertrust/horizon-helm/commit/380c7cdc4d0df97334a55234417a420868e49db2))
* Remove the serialize-messages = on form the pekko.conf ([#203](https://github.com/evertrust/horizon-helm/issues/203)) ([91c6da2](https://github.com/evertrust/horizon-helm/commit/91c6da25d454a4bd068675402b8b55f437502a50))

## [2.0.5](https://github.com/evertrust/horizon-helm/compare/v2.0.4...v2.0.5) (2026-02-04)


### Bug Fixes

* bump horizon-migration to 1.9.0 ([#201](https://github.com/evertrust/horizon-helm/issues/201)) ([1c0bceb](https://github.com/evertrust/horizon-helm/commit/1c0bceb47168f5490fc7c46c346beba417481249))

## [2.0.4](https://github.com/evertrust/horizon-helm/compare/v2.0.3...v2.0.4) (2026-02-04)


### Bug Fixes

* bump horizon to 2.8.2 and horizon-migration to 1.8.0 ([#199](https://github.com/evertrust/horizon-helm/issues/199)) ([126f2d6](https://github.com/evertrust/horizon-helm/commit/126f2d69d147ac5d06774393edb05af6b10cb939))

## [2.0.3](https://github.com/evertrust/horizon-helm/compare/v2.0.2...v2.0.3) (2026-01-12)


### Bug Fixes

* bump horizon 2.8.1 ([#189](https://github.com/evertrust/horizon-helm/issues/189)) ([8019cde](https://github.com/evertrust/horizon-helm/commit/8019cdeb9cb227284406133a2f6943458aa4ae96))

## [2.0.2](https://github.com/evertrust/horizon-helm/compare/v2.0.1...v2.0.2) (2025-12-17)


### Bug Fixes

* allow mounting volumes on the temporary database ([#180](https://github.com/evertrust/horizon-helm/issues/180)) ([887a494](https://github.com/evertrust/horizon-helm/commit/887a494d8ba8b1392f26cfbc3c724aeab4e9feb5))

## [2.0.1](https://github.com/evertrust/horizon-helm/compare/v2.0.0...v2.0.1) (2025-12-03)


### Bug Fixes

* **upgrade:** bump to 1.0.1 ([#178](https://github.com/evertrust/horizon-helm/issues/178)) ([2354306](https://github.com/evertrust/horizon-helm/commit/23543067b3ce92abdc1e53db6c78106842d487f0))

## [2.0.0](https://github.com/evertrust/horizon-helm/compare/v1.0.4...v2.0.0) (2025-12-03)


### ⚠ BREAKING CHANGES

* horizon 2.8 support ([#155](https://github.com/evertrust/horizon-helm/issues/155))

### Features

* horizon 2.8 support ([#155](https://github.com/evertrust/horizon-helm/issues/155)) ([3020759](https://github.com/evertrust/horizon-helm/commit/302075953b06a745b51495ed4f32f13a0fc3d3d3))

## [1.0.4](https://github.com/evertrust/horizon-helm/compare/v1.0.3...v1.0.4) (2025-12-01)


### Bug Fixes

* bump horizon 2.7.14 ([#170](https://github.com/evertrust/horizon-helm/issues/170)) ([b793ee6](https://github.com/evertrust/horizon-helm/commit/b793ee61a2106c87587109a282012bbf060315d6))


## [1.0.3](https://github.com/evertrust/horizon-helm/compare/v1.0.2...v1.0.3) (2025-11-21)


### Bug Fixes

* bump horizon 2.7.13 ([#166](https://github.com/evertrust/horizon-helm/issues/166)) ([beeea7d](https://github.com/evertrust/horizon-helm/commit/beeea7d10848365dab82a05dd35ecdf17a5747c6))

## [1.0.2](https://github.com/evertrust/horizon-helm/compare/v1.0.1...v1.0.2) (2025-10-23)


### Bug Fixes

* bump horizon 2.7.12 ([#162](https://github.com/evertrust/horizon-helm/issues/162)) ([b344a5d](https://github.com/evertrust/horizon-helm/commit/b344a5d347654f224fae0d2094efdac207593b47))

## [1.0.1](https://github.com/evertrust/horizon-helm/compare/v1.0.0...v1.0.1) (2025-10-08)


### Bug Fixes

* bump backup toolbox ([#153](https://github.com/evertrust/horizon-helm/issues/153)) ([d3cbde7](https://github.com/evertrust/horizon-helm/commit/d3cbde7a12f19c8f8953b6975cfcb6b4b5ca48f8))

## [1.0.0](https://github.com/evertrust/horizon-helm/compare/v0.24.1...v1.0.0) (2025-10-07)


### ⚠ BREAKING CHANGES

* use the official mongodb image ([#148](https://github.com/evertrust/horizon-helm/issues/148))

### Features

* add flavored images ([#149](https://github.com/evertrust/horizon-helm/issues/149)) ([14754c1](https://github.com/evertrust/horizon-helm/commit/14754c18256291dd48c2b67f8fcebe510e7b6818))
* use the official mongodb image ([#148](https://github.com/evertrust/horizon-helm/issues/148)) ([764d8f1](https://github.com/evertrust/horizon-helm/commit/764d8f1a66eb4955b6ed93013564a451454c446f))


### Bug Fixes

* mongodb deployment securityContext indentation ([#152](https://github.com/evertrust/horizon-helm/issues/152)) ([11404ec](https://github.com/evertrust/horizon-helm/commit/11404ec3d087d4b70f0199e555f9f7dae0ed1d1d))

## [0.24.1](https://github.com/evertrust/horizon-helm/compare/v0.24.0...v0.24.1) (2025-09-12)


### Bug Fixes

* bump horizon 2.7.11 ([#139](https://github.com/evertrust/horizon-helm/issues/139)) ([91e1e07](https://github.com/evertrust/horizon-helm/commit/91e1e07e6ef1fe553331a7c60dcfdddd0629eebe))

## [0.24.0](https://github.com/evertrust/horizon-helm/compare/v0.23.5...v0.24.0) (2025-09-09)


### Features

* **backup:** support affinity ([#137](https://github.com/evertrust/horizon-helm/issues/137)) ([871734d](https://github.com/evertrust/horizon-helm/commit/871734d23e2967e0ffc936b1af36f7c63799562b))

## [0.23.5](https://github.com/evertrust/horizon-helm/compare/v0.23.4...v0.23.5) (2025-09-02)


### Bug Fixes

* bump horizon 2.7.10 ([#134](https://github.com/evertrust/horizon-helm/issues/134)) ([5932068](https://github.com/evertrust/horizon-helm/commit/5932068fe93c665dffc03f84b663ae034c18291d))
* **upgrade:** propagate labels ([#135](https://github.com/evertrust/horizon-helm/issues/135)) ([6c4c9ab](https://github.com/evertrust/horizon-helm/commit/6c4c9aba8530a8873239939f02dd7a8b0cf87d9a))

## [0.23.4](https://github.com/evertrust/horizon-helm/compare/v0.23.3...v0.23.4) (2025-07-30)


### Bug Fixes

* **upgrade:** set appVersion when uprgade.to is not provided ([#163](https://github.com/evertrust/horizon-helm/issues/163)) ([2a60c35](https://github.com/evertrust/horizon-helm/commit/2a60c354c839b3ffdb148b01a3109761eb6e0ca9))


### Miscellaneous Chores

* release 0.25.0-rc.6 ([f2006be](https://github.com/evertrust/horizon-helm/commit/f2006beb7ff1841e065f98de359cf88d75bc9888))

## [0.25.0-rc.5](https://github.com/evertrust/horizon-helm/compare/v0.25.0-rc4...v0.25.0-rc.5) (2025-10-09)


### Bug Fixes

* **serviceAccount:** add pre-install, pre-uprgade, pre-rollback hooks ([#156](https://github.com/evertrust/horizon-helm/issues/156)) ([7e2d9de](https://github.com/evertrust/horizon-helm/commit/7e2d9debb2cd0fa6fee71be48e215fe40d2ea9d7))


### Miscellaneous Chores

* release 0.25.0-rc.5 ([e0b7506](https://github.com/evertrust/horizon-helm/commit/e0b7506b19a8e13844e127de40d1346acaa6c21c))

## [0.25.0-rc4](https://github.com/evertrust/horizon-helm/compare/v0.25.0-rc3...v0.25.0-rc4) (2025-10-01)


### Bug Fixes

* **upgrade-check:** shorten resource name ([#146](https://github.com/evertrust/horizon-helm/issues/146)) ([d74e615](https://github.com/evertrust/horizon-helm/commit/d74e615988875d18b7b69f62709221f4289cda58))


### Miscellaneous Chores

* release 0.25.0-rc4 ([0d39f45](https://github.com/evertrust/horizon-helm/commit/0d39f45acc195b33f6721197e4eebe7bc443a21a))

## [0.25.0-rc3](https://github.com/evertrust/horizon-helm/compare/v0.25.0-rc2...v0.25.0-rc3) (2025-10-01)


### Bug Fixes

* **upgrade-check:** shorten resource name ([#144](https://github.com/evertrust/horizon-helm/issues/144)) ([7d0c249](https://github.com/evertrust/horizon-helm/commit/7d0c24916a1c1df4a2142292ea1f6ea13a2da80a))


### Miscellaneous Chores

* release 0.25.0-rc3 ([df788b4](https://github.com/evertrust/horizon-helm/commit/df788b45e6e92883fbef7db55376c23ee3e55d65))

## [0.25.0-rc2](https://github.com/evertrust/horizon-helm/compare/v0.25.0-rc1...v0.25.0-rc2) (2025-09-30)


### Bug Fixes

* check rendering ([5ad1bfc](https://github.com/evertrust/horizon-helm/commit/5ad1bfc18c51c1f6ac1e55d4c0c4e1f0a74ad221))


### Miscellaneous Chores

* release 0.25.0-rc2 ([1da8b42](https://github.com/evertrust/horizon-helm/commit/1da8b42a3c325f6742f901006717e72c9d030a56))

## [0.25.0-rc1](https://github.com/evertrust/horizon-helm/compare/v0.24.0-rc4...v0.25.0-rc1) (2025-09-29)


### Features

* **upgrade:** add Compatibility check before upgrade ([#133](https://github.com/evertrust/horizon-helm/issues/133)) ([0d56189](https://github.com/evertrust/horizon-helm/commit/0d56189f18a3cb298e74400acc3f3411b0f26e32))


### Miscellaneous Chores

* release 0.25.0-rc1 ([6263655](https://github.com/evertrust/horizon-helm/commit/626365536108454a06b2f2c455c1aa52234e1331))

## [0.24.0-rc4](https://github.com/evertrust/horizon-helm/compare/v0.23.4...v0.24.0-rc4) (2025-07-31)


### Features

* **upgrade:** run upgrade post-upgrade ([301e030](https://github.com/evertrust/horizon-helm/commit/301e030d4fd78837f01863f70348833d314133e3))


### Miscellaneous Chores

* release 0.24.0-rc4 ([66eab7c](https://github.com/evertrust/horizon-helm/commit/66eab7ca56790c62654febe8bbe6437fdd649694))

## [0.23.4](https://github.com/evertrust/horizon-helm/compare/v0.23.3...v0.23.4) (2025-07-30)

### Bug Fixes

* **upgrade:** renderPullSecrets level and indentation ([#129](https://github.com/evertrust/horizon-helm/issues/129)) ([06fb72e](https://github.com/evertrust/horizon-helm/commit/06fb72eac36416e369de0797dae3843516a866c0))

## [0.24.0-rc3](https://github.com/evertrust/horizon-helm/compare/v0.24.0-rc2...v0.24.0-rc3) (2025-07-29)

### Bug Fixes

* **upgrade:** update migrate flags ([f844e56](https://github.com/evertrust/horizon-helm/commit/f844e567b42b9ba8e0132caacf8cd0b00f0d7247))

### Miscellaneous Chores

* release 0.24.0-rc3 ([05555ff](https://github.com/evertrust/horizon-helm/commit/05555ffacd962e572afa5a3248b16e2eef79a8dd))

## [0.24.0-rc2](https://github.com/evertrust/horizon-helm/compare/v0.24.0-rc1...v0.24.0-rc2) (2025-07-29)


### Bug Fixes

* **upgrade:** imagePullSecret indentation ([41b7763](https://github.com/evertrust/horizon-helm/commit/41b7763a44d78bac05bf97d9e5d8931762ab8655))


### Miscellaneous Chores

* release 0.24.0-rc2 ([f8efd87](https://github.com/evertrust/horizon-helm/commit/f8efd8785a663d483b739c1f173ec9c955005a47))

## [0.24.0-rc1](https://github.com/evertrust/horizon-helm/compare/v0.23.3...v0.24.0-rc1) (2025-07-29)


### Miscellaneous Chores

* release 0.24.0-rc1 ([d00d26f](https://github.com/evertrust/horizon-helm/commit/d00d26fe35887044053cdd6d1640d71eb20748ed))

## [0.23.3](https://github.com/evertrust/horizon-helm/compare/v0.23.2...v0.23.3) (2025-07-24)


### Bug Fixes

* properly render multiline extra config ([#122](https://github.com/evertrust/horizon-helm/issues/122)) ([a7d9012](https://github.com/evertrust/horizon-helm/commit/a7d9012cbe2bd3b1e3de8d20f9dd5a980fe4781d))

## [0.23.2](https://github.com/evertrust/horizon-helm/compare/v0.23.1...v0.23.2) (2025-07-24)


### Bug Fixes

* bump horizon 2.7.9 ([#120](https://github.com/evertrust/horizon-helm/issues/120)) ([591c049](https://github.com/evertrust/horizon-helm/commit/591c0498b2b86e6d2769534f8aa300c5bfe4164b))

## [0.23.1](https://github.com/evertrust/horizon-helm/compare/v0.23.0...v0.23.1) (2025-07-16)


### Bug Fixes

* non string env values ([#118](https://github.com/evertrust/horizon-helm/issues/118)) ([5ffe5b0](https://github.com/evertrust/horizon-helm/commit/5ffe5b0f8f48fcf93addc5ca13326a54422031aa))

## [0.23.0](https://github.com/evertrust/horizon-helm/compare/v0.22.6...v0.23.0) (2025-07-16)


### Features

* support tolerations and nodeSelector for backup and upgrade jobs ([#111](https://github.com/evertrust/horizon-helm/issues/111)) ([b399719](https://github.com/evertrust/horizon-helm/commit/b399719fc3e6e8263df381c3aa92fed82f1df49e))

## [0.22.6](https://github.com/evertrust/horizon-helm/compare/v0.22.5...v0.22.6) (2025-07-10)


### Bug Fixes

* statefulset clustering fix ([#114](https://github.com/evertrust/horizon-helm/issues/114)) ([5c32031](https://github.com/evertrust/horizon-helm/commit/5c320311dce33bf87fc20773f7c85fdbb14739c0))

## [0.22.5](https://github.com/evertrust/horizon-helm/compare/v0.22.4...v0.22.5) (2025-07-09)


### Bug Fixes

* bump horizon 2.7.7 ([#112](https://github.com/evertrust/horizon-helm/issues/112)) ([fcbd054](https://github.com/evertrust/horizon-helm/commit/fcbd054f9665e3ef50cd2f3739a21508a047b221))

## [0.22.4](https://github.com/evertrust/horizon-helm/compare/v0.22.3...v0.22.4) (2025-06-19)


### Bug Fixes

* **hpa:** support StatefulSet target ref ([#108](https://github.com/evertrust/horizon-helm/issues/108)) ([b9956bc](https://github.com/evertrust/horizon-helm/commit/b9956bc6fb4f3475ebdd67e1557f23d5ee2f3686))

## [0.22.3](https://github.com/evertrust/horizon-helm/compare/v0.22.2...v0.22.3) (2025-06-13)


### Bug Fixes

* add internal config injector ([#106](https://github.com/evertrust/horizon-helm/issues/106)) ([e71b2d5](https://github.com/evertrust/horizon-helm/commit/e71b2d577f337ca67e27444dd8b2d349268c6aa8))
* statefulset strategy ([#105](https://github.com/evertrust/horizon-helm/issues/105)) ([1fe76d3](https://github.com/evertrust/horizon-helm/commit/1fe76d31771034793f17441f6cbbc4162f78fd98))

## [0.22.2](https://github.com/evertrust/horizon-helm/compare/v0.22.1...v0.22.2) (2025-06-06)


### Bug Fixes

* bump horizon 2.7.6 ([#103](https://github.com/evertrust/horizon-helm/issues/103)) ([382090b](https://github.com/evertrust/horizon-helm/commit/382090b3e85aa7cb8e9c098dc2e7bb8582faa6ae))

## [0.22.1](https://github.com/evertrust/horizon-helm/compare/v0.22.0...v0.22.1) (2025-06-03)


### Bug Fixes

* application.conf newline template ([#100](https://github.com/evertrust/horizon-helm/issues/100)) ([8ca8131](https://github.com/evertrust/horizon-helm/commit/8ca813152b1a163eee1d5e92b91e4db754dc5a53))
* create rbac when an external service account is used ([#101](https://github.com/evertrust/horizon-helm/issues/101)) ([51fa4ee](https://github.com/evertrust/horizon-helm/commit/51fa4ee2220940cd57fb0b18472c9f5fce58da10))

## [0.22.0](https://github.com/evertrust/horizon-helm/compare/v0.21.0...v0.22.0) (2025-05-13)


### Features

* add json event logger by default ([#98](https://github.com/evertrust/horizon-helm/issues/98)) ([a4bf147](https://github.com/evertrust/horizon-helm/commit/a4bf147fb15a96de1b0000c844e8ec4573d00212))

## [0.21.0](https://github.com/evertrust/horizon-helm/compare/v0.20.1...v0.21.0) (2025-05-12)


### Features

* add service account support ([#95](https://github.com/evertrust/horizon-helm/issues/95)) ([aab6629](https://github.com/evertrust/horizon-helm/commit/aab6629cdeaee18847ca1b0500337455554ecb02))


### Bug Fixes

* update repository URLs to use OCI format ([#97](https://github.com/evertrust/horizon-helm/issues/97)) ([ddd1f9d](https://github.com/evertrust/horizon-helm/commit/ddd1f9da6989f2d38fbe280d2b25d0aa4c2324aa))

## [0.20.1](https://github.com/evertrust/horizon-helm/compare/v0.20.0...v0.20.1) (2025-05-07)


### Bug Fixes

* bump horizon 2.7.5 ([#94](https://github.com/evertrust/horizon-helm/issues/94)) ([1b84794](https://github.com/evertrust/horizon-helm/commit/1b84794dc9e791726fc90f46c2ee413f628fc38c))
* disable metrics for span processing ([#92](https://github.com/evertrust/horizon-helm/issues/92)) ([4fc49b3](https://github.com/evertrust/horizon-helm/commit/4fc49b3d82a33ac7da6e5bc93784b5ae8d7ddee5))

## [0.20.0](https://github.com/evertrust/horizon-helm/compare/v0.19.5...v0.20.0) (2025-03-27)


### Features

* **analytics:** enhance analytics persistency with statefuleset ([#84](https://github.com/evertrust/horizon-helm/issues/84)) ([efd2087](https://github.com/evertrust/horizon-helm/commit/efd208784291cb0fc7eead94d591aa7ee6d19d6b))


### Bug Fixes

* **backup:** propagate labels and annotation to jolsb and job's pod ([#86](https://github.com/evertrust/horizon-helm/issues/86)) ([2308ad5](https://github.com/evertrust/horizon-helm/commit/2308ad50d9d2e9a51f9b5e1c1d9315f030ab7d88))
* **typo:** persistence ([#88](https://github.com/evertrust/horizon-helm/issues/88)) ([572ab80](https://github.com/evertrust/horizon-helm/commit/572ab80d5fb8c81a55c5ce70443fa77f6de00b22))

## [0.19.5](https://github.com/evertrust/horizon-helm/compare/v0.19.4...v0.19.5) (2025-03-26)


### Bug Fixes

* bump horizon 2.7.4 ([#82](https://github.com/evertrust/horizon-helm/issues/82)) ([1f49d07](https://github.com/evertrust/horizon-helm/commit/1f49d076714f726cb0e31bcd303c4a4d67179d02))

## [0.19.4](https://github.com/evertrust/horizon-helm/compare/v0.19.3...v0.19.4) (2025-03-07)


### Bug Fixes

* fix rendering when smtp types are not strings ([#80](https://github.com/evertrust/horizon-helm/issues/80)) ([5955d05](https://github.com/evertrust/horizon-helm/commit/5955d05a7f5490ce7ea3e64a9a14db9dd0aa712c))

## [0.19.3](https://github.com/evertrust/horizon-helm/compare/v0.19.2...v0.19.3) (2025-03-07)


### Bug Fixes

* skip injecting smtp env when empty ([#78](https://github.com/evertrust/horizon-helm/issues/78)) ([e177408](https://github.com/evertrust/horizon-helm/commit/e1774082bccdb4c27d0239bf0727f19fd8fb4ef8))

## [0.19.2](https://github.com/evertrust/horizon-helm/compare/v0.19.1...v0.19.2) (2025-03-05)


### Bug Fixes

* bump horizon 2.7.3 ([#73](https://github.com/evertrust/horizon-helm/issues/73)) ([8337531](https://github.com/evertrust/horizon-helm/commit/83375319aa2b597bd97ea63b907c1c83d8060aec))

## [0.19.1](https://github.com/evertrust/horizon-helm/compare/v0.19.0...v0.19.1) (2025-02-26)


### Bug Fixes

* bump horizon 2.7.2 ([#71](https://github.com/evertrust/horizon-helm/issues/71)) ([02711c6](https://github.com/evertrust/horizon-helm/commit/02711c6174c8ac08b6079f1b595d875af9d08512))

## [0.19.0](https://github.com/evertrust/horizon-helm/compare/v0.18.1...v0.19.0) (2025-02-03)


### Features

* **ingress:** remove app-root redirect ([#69](https://github.com/evertrust/horizon-helm/issues/69)) ([47fde1b](https://github.com/evertrust/horizon-helm/commit/47fde1be76346770b96faab6d2bdcd70e3e79196))

## [0.18.1](https://github.com/evertrust/horizon-helm/compare/v0.18.0...v0.18.1) (2025-01-24)


### Bug Fixes

* **rbac:** move end template condition to the end of file ([#67](https://github.com/evertrust/horizon-helm/issues/67)) ([ee96d75](https://github.com/evertrust/horizon-helm/commit/ee96d75d50d3ea20f1819ad066c212758893ec1c))

## [0.18.0](https://github.com/evertrust/horizon-helm/compare/v0.17.0...v0.18.0) (2025-01-24)


### Features

* **rbac:** ability to disable rbac creation ([#66](https://github.com/evertrust/horizon-helm/issues/66)) ([0516f04](https://github.com/evertrust/horizon-helm/commit/0516f0492134ea18c4b5f1bfec87d34274f322ff))


### Bug Fixes

* bump horizon 2.7.1 ([#64](https://github.com/evertrust/horizon-helm/issues/64)) ([c6817d2](https://github.com/evertrust/horizon-helm/commit/c6817d2e304ec2b10f8483de0f3949a6c9048ce2))

## [0.17.0](https://github.com/evertrust/horizon-helm/compare/v0.16.0...v0.17.0) (2025-01-15)


### Features

* **metrics:** enable horizon advanced metrics ([#62](https://github.com/evertrust/horizon-helm/issues/62)) ([d4aebf3](https://github.com/evertrust/horizon-helm/commit/d4aebf3687b12eab9ce8ef2f5d99760f60f4c9e1))

## [0.16.0](https://github.com/evertrust/horizon-helm/compare/v0.15.0...v0.16.0) (2025-01-15)


### Features

* **analytics:** support analytics ([d575ed0](https://github.com/evertrust/horizon-helm/commit/d575ed08028431c8ed839e86df4e218a4851733e))
* **leases:** switch to native kubernetes leases ([bca9198](https://github.com/evertrust/horizon-helm/commit/bca9198383c6546effa03e3debcbb0af27590ea6))

## [0.15.0](https://github.com/evertrust/horizon-helm/compare/v0.14.11...v0.15.0) (2025-01-10)


### Features

* **healthcheck:** update readiness and liveness probs ([#48](https://github.com/evertrust/horizon-helm/issues/48)) ([cccf28e](https://github.com/evertrust/horizon-helm/commit/cccf28e6a9a52bcb6977c73d0af0fac716a856c9))


### Bug Fixes

* bump horizon 2.7.0 ([#52](https://github.com/evertrust/horizon-helm/issues/52)) ([04df269](https://github.com/evertrust/horizon-helm/commit/04df2697986cc2b9b71adfd420e3f12b656dd7c6))

## [0.14.11](https://github.com/evertrust/horizon-helm/compare/v0.14.10...v0.14.11) (2025-01-07)


### Bug Fixes

* **upgrade:** script hotfix to r1 ([#49](https://github.com/evertrust/horizon-helm/issues/49)) ([5fe06b8](https://github.com/evertrust/horizon-helm/commit/5fe06b877351d20f303143687f1c5343ea7e38ba))

## [0.14.10](https://github.com/evertrust/horizon-helm/compare/v0.14.9...v0.14.10) (2024-12-19)


### Bug Fixes

* bump horizon 2.6.9 ([#41](https://github.com/evertrust/horizon-helm/issues/41)) ([0e4d7cd](https://github.com/evertrust/horizon-helm/commit/0e4d7cd6848ed43005ea38abcbe3bb775fdaf4c7))

## [0.14.9](https://github.com/evertrust/horizon-helm/compare/v0.14.8...v0.14.9) (2024-12-13)


### Bug Fixes

* toolbox bump to 0.3.0 ([#39](https://github.com/evertrust/horizon-helm/issues/39)) ([228feaf](https://github.com/evertrust/horizon-helm/commit/228feaf7218f2874b300e55379d0ce0fc74a1362))

## [0.14.8](https://github.com/evertrust/horizon-helm/compare/v0.14.7...v0.14.8) (2024-12-10)


### Bug Fixes

* security context rollback ([#37](https://github.com/evertrust/horizon-helm/issues/37)) ([c247ac8](https://github.com/evertrust/horizon-helm/commit/c247ac8e2fadd8dea35b878188f8cf2af09a6211))

## [0.14.7](https://github.com/evertrust/horizon-helm/compare/v0.14.6...v0.14.7) (2024-12-09)


### Bug Fixes

* cronJob name lenght ([#35](https://github.com/evertrust/horizon-helm/issues/35)) ([a659ada](https://github.com/evertrust/horizon-helm/commit/a659ada609811252fd98505ebea22b2e30200407))

## [0.14.6](https://github.com/evertrust/horizon-helm/compare/v0.14.5...v0.14.6) (2024-12-09)


### Bug Fixes

* set resource limit/request and security context for upgrade/back… ([#33](https://github.com/evertrust/horizon-helm/issues/33)) ([cfe4082](https://github.com/evertrust/horizon-helm/commit/cfe4082b447c10621e3073ee5c1258c2af81a224))

## [0.14.5](https://github.com/evertrust/horizon-helm/compare/v0.14.4...v0.14.5) (2024-12-06)


### Bug Fixes

* backup command ([c955a6c](https://github.com/evertrust/horizon-helm/commit/c955a6c95c01901d96c702e2999bcff15ba63fac))

## [0.14.4](https://github.com/evertrust/horizon-helm/compare/v0.14.3...v0.14.4) (2024-12-06)


### Bug Fixes

* **backup:** use args instead of command for backup ([2bb7d37](https://github.com/evertrust/horizon-helm/commit/2bb7d37d77a8afdf8556b8f15ead035ed076bedc))

## [0.14.3](https://github.com/evertrust/horizon-helm/compare/v0.14.2...v0.14.3) (2024-12-06)


### Bug Fixes

* **backup:** add toolbox exec path ([f2e7861](https://github.com/evertrust/horizon-helm/commit/f2e7861acb4a29e879e80ba5c723f2341c76c761))

## [0.14.2](https://github.com/evertrust/horizon-helm/compare/v0.14.1...v0.14.2) (2024-12-06)


### Bug Fixes

* **backup:** remove global registry override for backup image ([09fdfa2](https://github.com/evertrust/horizon-helm/commit/09fdfa287550f6735db9f78736f90ba4405e9631))

## [0.14.1](https://github.com/evertrust/horizon-helm/compare/v0.14.0...v0.14.1) (2024-12-06)


### Bug Fixes

* **backup:** set restartPolicy to Never for job ([c28e71f](https://github.com/evertrust/horizon-helm/commit/c28e71f8dcfa8ea88559e343592be45a126ad4cb))

## [0.14.0](https://github.com/evertrust/horizon-helm/compare/v0.13.0...v0.14.0) (2024-12-06)


### Features

* **backup:** add backup support ([#26](https://github.com/evertrust/horizon-helm/issues/26)) ([115b1ba](https://github.com/evertrust/horizon-helm/commit/115b1ba6f6e05c97a1079eb5c3eb621ec2c03dc9))


### Bug Fixes

* bump toolbox version ([f6992a3](https://github.com/evertrust/horizon-helm/commit/f6992a34f334001f2c2d963b016bc70fca2f52ac))

## [0.13.0](https://github.com/evertrust/horizon-helm/compare/v0.12.3...v0.13.0) (2024-11-21)


### Features

* **metrics:** support metrics configuration ([#24](https://github.com/evertrust/horizon-helm/issues/24)) ([6f269ed](https://github.com/evertrust/horizon-helm/commit/6f269ed67e230a84c19e800692e5db4934dbbbd7))

## [0.12.3](https://github.com/evertrust/horizon-helm/compare/v0.12.2...v0.12.3) (2024-11-20)


### Bug Fixes

* bump horizon 2.6.8 ([#22](https://github.com/evertrust/horizon-helm/issues/22)) ([3160cf3](https://github.com/evertrust/horizon-helm/commit/3160cf35f421a7f4f8a881ae13f9bd16dff84c58))

## [0.12.2](https://github.com/evertrust/horizon-helm/compare/v0.12.1...v0.12.2) (2024-11-12)


### Bug Fixes

* bump horizon 2.6.7 ([#20](https://github.com/evertrust/horizon-helm/issues/20)) ([9adacf1](https://github.com/evertrust/horizon-helm/commit/9adacf11eff13c659fac81cf03474591d4c38bad))

## [0.12.1](https://github.com/evertrust/horizon-helm/compare/v0.12.0...v0.12.1) (2024-10-28)


### Bug Fixes

* bump horizon 2.6.6 ([#18](https://github.com/evertrust/horizon-helm/issues/18)) ([7999219](https://github.com/evertrust/horizon-helm/commit/79992190c18d346dd71a6cce823fbd604ad1558a))

## [0.12.0](https://github.com/evertrust/horizon-helm/compare/v0.11.5...v0.12.0) (2024-10-25)


### Features

* **intialAdminHashPassword:** support ([#15](https://github.com/evertrust/horizon-helm/issues/15)) ([1765372](https://github.com/evertrust/horizon-helm/commit/17653725c401fa02b43c4b9718977fc658bc73bc))


### Bug Fixes

* bump horizon 2.6.5 ([#17](https://github.com/evertrust/horizon-helm/issues/17)) ([2935eb4](https://github.com/evertrust/horizon-helm/commit/2935eb49b945b0568ffa0a9874ddb2abbfc46e32))

## [0.11.5](https://github.com/evertrust/horizon-helm/compare/v0.11.4...v0.11.5) (2024-10-15)


### Bug Fixes

* bump horizon 2.6.4 ([#13](https://github.com/evertrust/horizon-helm/issues/13)) ([7e7be0f](https://github.com/evertrust/horizon-helm/commit/7e7be0fef8d41f0591583a91273b81619e967d0a))

## [0.11.4](https://github.com/evertrust/horizon-helm/compare/v0.11.3...v0.11.4) (2024-10-07)


### Bug Fixes

* bump horizon 2.6.3 ([#11](https://github.com/evertrust/horizon-helm/issues/11)) ([4aceef1](https://github.com/evertrust/horizon-helm/commit/4aceef13ceacabbd00b73a381a614f269b7d9b68))

## [0.11.3](https://github.com/evertrust/horizon-helm/compare/0.11.2...v0.11.3) (2024-10-03)


### Bug Fixes

* **ci:** use release-please ([bae07f3](https://github.com/evertrust/horizon-helm/commit/bae07f3e91b3b70fd10fb534831a8317aa76ee3b))
* removed default event expiration ttl ([ecaa689](https://github.com/evertrust/horizon-helm/commit/ecaa689dfdd30a4f82d327bf02ef53d5f54d3bd2))
