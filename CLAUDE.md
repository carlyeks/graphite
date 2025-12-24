# CLAUDE.md - Graphite Chef Cookbook

## Project Overview

This is a Chef cookbook for installing and configuring **Graphite**, a highly scalable real-time graphing system. Graphite consists of three main components:
- **Whisper**: Fixed-size database for storing time-series data
- **Carbon**: High-performance service for receiving time-series data
- **Graphite Web**: Django web application for rendering graphs on-demand

**Maintainer**: Heavy Water Software Inc.
**License**: Apache 2.0
**Version**: 0.4.8

## Codebase Structure

```
/home/user/graphite/
├── attributes/           # Node attribute definitions
│   ├── default.rb       # Main configuration attributes
│   ├── carbon_cache.rb  # Carbon cache specific attributes
│   ├── carbon_relay.rb  # Carbon relay attributes
│   ├── carbon_aggregator.rb  # Carbon aggregator attributes
│   └── uwsgi.rb        # uWSGI server attributes
├── recipes/             # Chef recipes (24 total)
│   ├── default.rb      # Main recipe orchestrating installation
│   ├── carbon.rb       # Carbon daemon configuration
│   ├── carbon_cache.rb # Carbon cache setup
│   ├── carbon_relay.rb # Carbon relay setup
│   ├── carbon_aggregator.rb  # Carbon aggregator setup
│   ├── web.rb          # Graphite web interface
│   ├── apache.rb       # Apache web server setup
│   ├── uwsgi.rb        # uWSGI alternative to Apache
│   ├── whisper.rb      # Whisper database installation
│   ├── federated.rb    # Federated graphite setup
│   └── *_init.rb       # Init-based service recipes
│   └── *_runit.rb      # Runit-based service recipes
│   └── *_upstart.rb    # Upstart-based service recipes
├── templates/default/   # ERB templates for config files
│   ├── carbon.conf.erb # Carbon daemon configuration
│   ├── local_settings.py.erb  # Django settings
│   ├── graphite-vhost.conf.erb  # Apache vhost config
│   ├── storage.conf.erb  # Storage schema config
│   └── *.erb           # Various service and config templates
├── libraries/           # Helper functions
│   ├── helpers.rb      # Service discovery helpers
│   └── matchers.rb     # ChefSpec matchers
├── files/default/       # Static files
│   └── graphite.db     # SQLite database template
├── spec/                # Unit tests (ChefSpec)
│   └── unit/
│       ├── libraries/
│       └── recipes/
├── test/                # Integration tests
│   ├── integration/    # Test Kitchen integration tests
│   │   ├── default/    # BATS and ServerSpec tests
│   │   ├── carbon-cache/
│   │   ├── carbon-relay/
│   │   ├── carbon-aggregator/
│   │   ├── federated/
│   │   ├── ssl/
│   │   └── uwsgi/
│   └── kitchen/        # Test cookbook dependencies
├── metadata.rb         # Cookbook metadata and dependencies
├── .kitchen.yml        # Test Kitchen configuration
├── Rakefile            # Rake tasks for testing
└── README.md           # User-facing documentation
```

## Key Components

### 1. Attributes (`attributes/`)

Attributes define configurable values for the cookbook. The main categories are:

- **Installation**: `version`, `install_type`, `package_names`
- **Web Server**: `web_server` (apache/uwsgi), `listen_port`, `ssl` settings
- **Carbon Services**: `carbon.caches`, `carbon.relay`, `carbon.aggregator`
- **Storage**: `storage_schemas`, `storage_aggregation`, `relay_rules`
- **Authentication**: `password`, `encrypted_data_bag`, LDAP settings
- **Database**: Django database configuration (SQLite/MySQL)

**Location**: `attributes/default.rb:1-101` for core settings

### 2. Recipes (`recipes/`)

24 recipes organized by functionality:

**Main Recipes**:
- `default.rb`: Orchestrates full Graphite installation
- `packages.rb`: Installs required system packages
- `user.rb`: Creates Graphite user accounts

**Component Recipes**:
- `whisper.rb`: Installs Whisper time-series database
- `carbon.rb`: Configures Carbon daemon base settings
- `carbon_cache.rb`: Sets up Carbon cache service
- `carbon_relay.rb`: Configures Carbon relay for distribution
- `carbon_aggregator.rb`: Sets up Carbon aggregator for rollups
- `web.rb`: Installs and configures Graphite web interface

**Service Management** (per component):
- `*_init.rb`: SysV init scripts
- `*_runit.rb`: Runit service supervision
- `*_upstart.rb`: Upstart service management

**Web Servers**:
- `apache.rb`: Apache with mod_wsgi
- `uwsgi.rb`: uWSGI application server
- `uwsgi_runit.rb`, `uwsgi_upstart.rb`: uWSGI service managers

**Special Purpose**:
- `federated.rb`: Multi-server Graphite federation

### 3. Templates (`templates/default/`)

ERB templates generate configuration files:

- `carbon.conf.erb`: Main Carbon daemon configuration
- `local_settings.py.erb`: Django settings for Graphite web (9186 bytes)
- `graphite-vhost.conf.erb`: Apache virtual host configuration
- `storage.conf.erb`: Whisper storage schema definitions
- `aggregation-rules.conf.erb`: Carbon aggregation rules
- `relay-rules.conf.erb`: Carbon relay routing rules
- `sv-*.erb`: Runit service scripts
- `*.upstart.erb`: Upstart service configurations
- `*.init.erb`: SysV init scripts

### 4. Libraries (`libraries/`)

Ruby helper functions:

- `helpers.rb`: `find_carbon_cache_services(node)` - Service discovery based on `service_type`
- `matchers.rb`: ChefSpec custom matchers for testing

## Development Workflow

### Setting Up Development Environment

1. Install dependencies:
   ```bash
   bundle install
   ```

2. Run style checks:
   ```bash
   rake style:chef    # Foodcritic (Chef linting)
   rake style:ruby    # Rubocop (Ruby linting)
   rake style         # All style checks
   ```

3. Run unit tests:
   ```bash
   rake unit          # ChefSpec tests
   ```

4. Run integration tests:
   ```bash
   kitchen test       # Test Kitchen with Vagrant
   ```

### Testing Strategy

**Three-Layer Testing Approach**:

1. **Style/Linting**:
   - **Foodcritic**: Chef cookbook style checks
   - **Rubocop**: Ruby code style (`.rubocop.yml`)
   - Run via: `rake style`

2. **Unit Tests** (ChefSpec):
   - Located in: `spec/unit/`
   - Test individual recipes and libraries
   - Examples: `spec/unit/recipes/carbon_cache_spec.rb`
   - Run via: `rake unit`

3. **Integration Tests** (Test Kitchen):
   - Located in: `test/integration/`
   - Test suites defined in: `.kitchen.yml`
   - Platforms: Ubuntu 12.04, CentOS 6.4
   - Test frameworks: BATS (bash), ServerSpec (Ruby)
   - Test suites:
     - `default`: Standard installation
     - `carbon-cache`: Multiple cache instances
     - `carbon-relay`: Relay configuration
     - `carbon-aggregator`: Aggregation rules
     - `federated`: Multi-server setup
     - `ssl`: SSL/TLS configuration
     - `uwsgi`: uWSGI web server
   - Run via: `kitchen test`

### Travis CI

Configured in `.travis.yml` to run unit tests on commits:
```bash
rake travis:ci
```

## Configuration Patterns

### Attribute Organization

Attributes follow a hierarchical namespace pattern:

```ruby
node['graphite']['component']['subcomponent']['setting']
```

Examples:
- `node['graphite']['version']` - Top-level version
- `node['graphite']['carbon']['caches']['a']['line_receiver_port']` - Nested cache configuration
- `node['graphite']['web']['database']['ENGINE']` - Web component database setting

### Storage Schemas

Define retention policies as arrays of hashes:

```ruby
node['graphite']['storage_schemas'] = [
  {
    'name' => 'carbon',
    'pattern' => /^carbon\./,
    'retentions' => '1m:10d'  # 1-minute data for 10 days
  }
]
```

**Location**: Set in wrapper cookbooks or attributes

### Relay Rules

Define metric routing for distributed setups:

```ruby
node['graphite']['relay_rules'] = [
  {
    'name' => 'example_pattern',
    'pattern' => /^mydata\.foo\..+/,
    'destinations' => ['10.1.2.3:2004']
  },
  {
    'name' => 'default',
    'default' => true,
    'destinations' => ['10.1.2.5:2004']
  }
]
```

## Key Conventions

### Service Type Selection

Carbon services support multiple init systems via `node['graphite']['carbon']['service_type']`:
- `runit` (default): Process supervision
- `init`: SysV init scripts
- `upstart`: Ubuntu/Debian upstart

**Pattern**: Each component has three recipe variants:
- `carbon_cache.rb` - Base configuration
- `carbon_cache_runit.rb` - Runit service
- `carbon_cache_init.rb` - Init service
- `carbon_cache_upstart.rb` - Upstart service

### Web Server Selection

Controlled by `node['graphite']['web_server']`:
- `apache` (default): Apache with mod_wsgi
- `uwsgi`: uWSGI application server

**User/Group Convention**:
```ruby
# attributes/default.rb:83-90
case node['graphite']['web_server']
when 'apache'
  default['graphite']['user_account'] = node['apache']['user']
  default['graphite']['group_account'] = node['apache']['group']
when 'uwsgi'
  default['graphite']['user_account'] = 'graphite'
  default['graphite']['group_account'] = 'graphite'
end
```

### Template Variables

Templates use instance variables from the cookbook:
- `@instance` - Carbon instance name (a, b, c)
- `@service` - Service type (cache, relay, aggregator)
- Access node attributes via `node['graphite']['...']`

### File Paths

Standard directory structure:
- Base: `/opt/graphite` (`node['graphite']['base_dir']`)
- Web app: `/opt/graphite/webapp` (`node['graphite']['doc_root']`)
- Storage: `/opt/graphite/storage` (`node['graphite']['storage_dir']`)
- Configuration: `/opt/graphite/conf/`

## Common Tasks for AI Assistants

### Adding New Configuration Options

1. **Add attribute** in `attributes/default.rb` or component-specific file
2. **Update template** in `templates/default/*.erb` to use new attribute
3. **Update README.md** attributes section
4. **Add test coverage** in `spec/unit/` for new behavior

### Adding Support for New Service Manager

1. Create new recipe: `recipes/carbon_cache_<manager>.rb`
2. Create service template: `templates/default/sv-<service>-<manager>-*.erb`
3. Update service type logic in main recipe
4. Add Test Kitchen suite in `.kitchen.yml`
5. Create integration tests in `test/integration/<suite>/`

### Modifying Carbon Configuration

1. Edit `templates/default/carbon.conf.erb`
2. Add/modify attributes in `attributes/carbon_*.rb`
3. Update specs in `spec/unit/recipes/carbon_*_spec.rb`
4. Test with: `kitchen converge carbon-cache`

### Debugging Issues

**Check logs**:
- Kitchen: `kitchen login <suite>` then check `/var/log/`
- Carbon logs: `/opt/graphite/storage/log/carbon-cache/`
- Web logs: Apache/uWSGI logs depending on `web_server`

**Verify installation**:
```bash
kitchen converge <suite>  # Apply recipe
kitchen verify <suite>    # Run tests
kitchen login <suite>     # SSH to instance
```

## Integration Points

### Cookbook Dependencies

Defined in `metadata.rb:18-26`:
- `python` - Python installation and pip
- `apache2` - Apache web server
- `runit` (~> 1.0) - Process supervision
- `memcached` - Caching layer

**Suggested**:
- `systemd` - Modern init system support
- `graphiti` - Dashboard companion
- `delayed_evaluator` - Required for AWS environments

### Data Bags

**Optional encrypted data bag** for password management:
- Set `node['graphite']['encrypted_data_bag']['name']`
- Falls back to `node['graphite']['password']` if not present
- Used in: `recipes/web.rb` for admin password setup

### Search

The `federated` recipe uses Chef search:
```ruby
# Find other graphite servers by role
search(:node, "role:#{node['graphite']['chef_role']}")
```

## Platform Support

**Tested Platforms** (metadata.rb:9-17):
- Ubuntu (10.04, 12.04)
- Debian
- RHEL/CentOS
- Amazon Linux
- Scientific Linux
- Oracle Linux
- Fedora

**Note**: Amazon Web Services requires `delayed_evaluator` cookbook in run list before `graphite`.

## Security Considerations

### SSL/TLS Configuration

Attributes for HTTPS:
- `node['graphite']['ssl']['enabled']` - Enable SSL
- `node['graphite']['ssl']['certificate_file']` - Cert path
- `node['graphite']['ssl']['certificate_key_file']` - Key path
- `node['graphite']['ssl']['cipher_suite']` - Cipher configuration

### Authentication

**Apache Basic Auth**:
- `node['graphite']['apache']['basic_auth']['enabled']`
- `node['graphite']['apache']['basic_auth']['user']`
- `node['graphite']['apache']['basic_auth']['pass']`

**LDAP**:
- `node['graphite']['web']['ldap']['SERVER']`
- `node['graphite']['web']['ldap']['USER_QUERY']`
- Configure in `local_settings.py.erb`

**Django Admin**:
- Password set via `node['graphite']['password']` or encrypted data bag
- Default: `change_me` (MUST be changed in production)

## Code Style Guidelines

### Ruby Style

Follow Rubocop rules (`.rubocop.yml`):
- 2-space indentation
- Single quotes for strings (unless interpolation needed)
- No trailing whitespace

### Chef Best Practices

- Use `include_recipe` for recipe dependencies
- Platform-specific logic via `case node['platform']`
- Resource notifications for service restarts
- Idempotent resource declarations

### Template Style

- ERB templates with `.erb` extension
- Ruby logic in `<% %>`, output in `<%= %>`
- Comment template variables at top of file
- Use node attributes for all configurable values

## Helpful Commands Reference

### Development
```bash
bundle install              # Install gem dependencies
rake -T                     # List all rake tasks
rake style                  # Run all style checks
rake unit                   # Run ChefSpec unit tests
```

### Testing
```bash
kitchen list                # List test instances
kitchen create <suite>      # Create test instance
kitchen converge <suite>    # Run Chef on instance
kitchen verify <suite>      # Run integration tests
kitchen test <suite>        # Full test cycle (destroy + create + converge + verify + destroy)
kitchen login <suite>       # SSH into test instance
kitchen destroy <suite>     # Destroy test instance
```

### Specific Test Suites
```bash
kitchen test default        # Standard installation
kitchen test carbon-cache   # Multiple cache instances
kitchen test carbon-relay   # Relay configuration
kitchen test carbon-aggregator  # Aggregation setup
kitchen test federated      # Multi-server federation
kitchen test ssl            # SSL configuration
kitchen test uwsgi          # uWSGI web server
```

## Version Information

- **Graphite Version**: 0.9.12 (default, configurable via `node['graphite']['version']`)
- **Twisted Version**: 11.1 (default)
- **Cookbook Version**: 0.4.8

## Additional Resources

- Graphite Documentation: http://graphite.readthedocs.org/
- Graphite Wiki: http://graphite.wikidot.com/
- Chef Documentation: https://docs.chef.io/
- Test Kitchen: https://kitchen.ci/

---

**Last Updated**: 2025-12-24
**For AI Assistants**: This file provides comprehensive context for understanding and modifying the Graphite Chef cookbook. When making changes, always maintain backward compatibility and follow existing patterns.
