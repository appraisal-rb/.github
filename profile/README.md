<a href="https://github.com/appraisal-rb"><img alt="appraisal-rb Logo by Aboling0, CC BY-SA 4.0" src="https://logos.galtzo.com/assets/images/appraisal-rb/avatar-192px.svg" width="14%" align="right"/></a>

# Appraisal RB

<!-- kettle-sponsors:shields:start -->
<a href="#corporate-sponsorship"><img src="https://logos.galtzo.com/assets/images/sponsors/shield/healthsherpa.svg" alt="sponsor: HealthSherpa"></a> <a href="#corporate-sponsorship"><img src="https://logos.galtzo.com/assets/images/sponsors/shield/microsoft.svg" alt="compute: Microsoft"></a> <a href="#corporate-sponsorship"><img src="https://logos.galtzo.com/assets/images/sponsors/shield/github.svg" alt="services: GitHub"></a>
<!-- kettle-sponsors:shields:end -->

Appraisal RB maintains Appraisal-compatible tooling for Ruby projects that need
repeatable dependency matrix generation, lint cleanup, and gem workspace
maintenance.

## Community And Support

[![Ruby Users Forum][ruby-forum-img]][ruby-forum]
[![Live Chat on Discord][discord-img]][discord]

Use the [appraisal-rb tag on RubyForum][ruby-forum] for questions, migration
notes, and longer-form support threads. Discord is available for live
coordination.

### Financial Support

Support appraisal-rb through [Open Collective][fund],
[GitHub Sponsors][sponsor], or [Liberapay][liberapay].

### Corporate Sponsorship

<!-- kettle-sponsors:cards:start -->
<a href="https://healthsherpa.com"><picture><source media="(max-width: 600px)" srcset="https://logos.galtzo.com/assets/images/sponsors/phone/healthsherpa.svg"><img src="https://logos.galtzo.com/assets/images/sponsors/healthsherpa.svg" align="top" alt="Sponsor: HealthSherpa - GitHub Sponsors =&gt; @pboling (maintainer)"></picture></a> <a href="https://opensource.microsoft.com"><picture><source media="(max-width: 600px)" srcset="https://logos.galtzo.com/assets/images/sponsors/phone/microsoft.svg"><img src="https://logos.galtzo.com/assets/images/sponsors/microsoft.svg" align="top" alt="Sponsor: Microsoft - Azure compute resources"></picture></a> <a href="https://github.com"><picture><source media="(max-width: 600px)" srcset="https://logos.galtzo.com/assets/images/sponsors/phone/github.svg"><img src="https://logos.galtzo.com/assets/images/sponsors/github.svg" align="top" alt="Sponsor: GitHub - Copilot Max"></picture></a>

<sub>Create sponsorship badges for your project with [kettle-sponsors](https://github.com/kettle-dev/kettle-sponsors).</sub>
<!-- kettle-sponsors:cards:end -->

## Projects

| Project | Description | RubyGems | Current CI | Funding |
|---------|-------------|----------|------------|---------|
| [appraisal2](https://github.com/appraisal-rb/appraisal2) | Find out what your Ruby gems are worth. | [![appraisal2][appraisal2-rank-img]][appraisal2-rank] | [![CI Current][appraisal2-ci-img]][appraisal2-ci] | [Open Collective][fund] / [GitHub Sponsors][sponsor] / [Liberapay][liberapay] |
| [appraisal2-rubocop](https://github.com/appraisal-rb/appraisal2-rubocop) | Run RuboCop cleanup after Appraisal2 gemfile generation. | [![appraisal2-rubocop][appraisal2-rubocop-rank-img]][appraisal2-rubocop-rank] | [![CI Current][appraisal2-rubocop-ci-img]][appraisal2-rubocop-ci] | [Open Collective][fund] / [GitHub Sponsors][sponsor] / [Liberapay][liberapay] |
| [gem_mine](https://github.com/appraisal-rb/gem_mine) | Tools for creating and cleaning up scaffolded Ruby gem workspaces. | [![gem_mine][gem-mine-rank-img]][gem-mine-rank] | [![CI Current][gem-mine-ci-img]][gem-mine-ci] | [Open Collective][fund] / [GitHub Sponsors][sponsor] / [Liberapay][liberapay] |
| [kettle-jem-appraisals](https://github.com/appraisal-rb/kettle-jem-appraisals) | Auto-generate Appraisal matrices for kettle-jem managed gems. | [![kettle-jem-appraisals][kettle-jem-appraisals-rank-img]][kettle-jem-appraisals-rank] | [![CI Current][kettle-jem-appraisals-ci-img]][kettle-jem-appraisals-ci] | [Open Collective][fund] / [GitHub Sponsors][sponsor] / [Liberapay][liberapay] |
| [setup-ruby-flash](https://github.com/appraisal-rb/setup-ruby-flash) | GitHub Action for fast Ruby and gem setup via rv, falling back to setup-ruby on old Rubies. | - | - | [Open Collective][fund] / [GitHub Sponsors][sponsor] / [Liberapay][liberapay] |

[ruby-forum]: https://www.rubyforum.org/tag/appraisal-rb
[ruby-forum-img]: https://img.shields.io/discourse/topics?server=https%3A%2F%2Fwww.rubyforum.org&style=for-the-badge&logo=discourse&label=Ruby%20Users%20Forum
[discord]: https://discord.gg/3qme4XHNKN
[discord-img]: https://img.shields.io/discord/1373797679469170758?style=for-the-badge&logo=discord
[fund]: https://opencollective.com/appraisal-rb
[sponsor]: https://github.com/sponsors/pboling
[liberapay]: https://liberapay.com/pboling/donate
[appraisal2-rank]: https://bestgems.org/gems/appraisal2
[appraisal2-rank-img]: https://img.shields.io/gem/rd/appraisal2.svg
[appraisal2-ci]: https://github.com/appraisal-rb/appraisal2/actions/workflows/current.yml
[appraisal2-ci-img]: https://github.com/appraisal-rb/appraisal2/actions/workflows/current.yml/badge.svg?branch=main
[appraisal2-rubocop-rank]: https://bestgems.org/gems/appraisal2-rubocop
[appraisal2-rubocop-rank-img]: https://img.shields.io/gem/rd/appraisal2-rubocop.svg
[appraisal2-rubocop-ci]: https://github.com/appraisal-rb/appraisal2-rubocop/actions/workflows/current.yml
[appraisal2-rubocop-ci-img]: https://github.com/appraisal-rb/appraisal2-rubocop/actions/workflows/current.yml/badge.svg?branch=main
[gem-mine-rank]: https://bestgems.org/gems/gem_mine
[gem-mine-rank-img]: https://img.shields.io/gem/rd/gem_mine.svg
[gem-mine-ci]: https://github.com/appraisal-rb/gem_mine/actions/workflows/current.yml
[gem-mine-ci-img]: https://github.com/appraisal-rb/gem_mine/actions/workflows/current.yml/badge.svg?branch=main
[kettle-jem-appraisals-rank]: https://bestgems.org/gems/kettle-jem-appraisals
[kettle-jem-appraisals-rank-img]: https://img.shields.io/gem/rd/kettle-jem-appraisals.svg
[kettle-jem-appraisals-ci]: https://github.com/appraisal-rb/kettle-jem-appraisals/actions/workflows/current.yml
[kettle-jem-appraisals-ci-img]: https://github.com/appraisal-rb/kettle-jem-appraisals/actions/workflows/current.yml/badge.svg?branch=main
