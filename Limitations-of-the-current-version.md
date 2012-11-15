The _Zanshin_ framework was mostly developed in the context of a [PhD thesis](http://eprints-phd.biblio.unitn.it/809/) by academics and has never had programmers exclusively assigned to develop it. As such, the framework is a prototype, far from production-quality software. 

Moreover, its current version --- **v0.92** --- has many limitations, providing opportunities for future work. Those are registered in the project's [issue tracker](https://github.com/sefms-disi-unitn/Zanshin/issues), but we summarize the most significant ones below. The items below are linked to the items in the issue tracker so you can follow their progress (if any) and leave us comments about them.

* [Issue #2](https://github.com/sefms-disi-unitn/Zanshin/issues/2): only "never fail" types of _AwReqs_ are currently supported. _Zanshin_ hasn't yet been integrated with the rule-based engine that analyzes the logs to conclude if any _AwReq_ has been violated. Instead, it triggers failure (or success) of any _AwReq_ whose target has failed (or succeeded);

* [Issue #6](https://github.com/sefms-disi-unitn/Zanshin/issues/6): exception handling is very primitive. If something goes wrong, _Zanshin_ won't be very friendly to anyone who's not a developer and doesn't know the framework's architecture. This is also mentioned in [Issue #10](https://github.com/sefms-disi-unitn/Zanshin/issues/10) with respect to _Zanshin's_ Remote API, as proper error handling for clients is even more important;

* [Issue #8](https://github.com/sefms-disi-unitn/Zanshin/issues/8): _Qualia_, the qualitative reconfiguration component of _Zanshin_, has only the bare minimum of its procedures implemented. This means that only the default, simple reconfiguration algorithm can be used;

* [Issue #11](https://github.com/sefms-disi-unitn/Zanshin/issues/11): the `gore` meta-model needs restructuring, as it is currently too permissive and contains a few errors, such as requiring that _AwReqs_ be placed under the root goal. Moreover, the current statechart for requirements needs improvement: new states such as `Inactive` or `Suspended` might be interesting in some situations;

* [Issue #12](https://github.com/sefms-disi-unitn/Zanshin/issues/12): enumerated parameters (which include variation points) are not currently supported by the reconfiguration algorithm. If you include a VP or an enumerated control variable in your model, the reconfiguration strategy will be deemed not-applicable by _Qualia_;

* [Issue #14](https://github.com/sefms-disi-unitn/Zanshin/issues/14): some components of the framework do not yet make the distinction between instance-level and class-level and don't yet manage different user sessions, which in some scenarios could cause undesired results from the framework.


If you find any other problems with the framework, don't hesitate to [create an issue](https://github.com/sefms-disi-unitn/Zanshin/issues/new) and if you are interested in helping out in _Zanshin_ development, [let me know](mailto:vitorsouza@gmail.com)! As you can see, there's a lot to be done!