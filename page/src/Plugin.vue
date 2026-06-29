<template>
  <div>
    <h2 class="mb-4">{{ $t('plugin_headscale_admin.title') }}</h2>

    <v-skeleton-loader v-if="loading" :loading="true" type="card" />

    <div v-else style="margin-bottom: 80px">
      <v-card class="mb-4 pa-0">
        <v-card-text class="d-flex align-center flex-wrap ga-4">
          <div class="d-flex align-center ga-2">
            <v-icon>mdi-server-network</v-icon>
            <span class="text-subtitle-1 font-weight-medium">
              {{ $t('plugin_headscale_admin.container') }}
              {{ status.container || $t('plugin_headscale_admin.not_configured') }}
            </span>
          </div>
          <div v-if="status.container" class="d-flex align-center ga-2">
            <v-icon :color="status.running ? 'green' : 'red'" size="small">mdi-circle</v-icon>
            <span>{{ status.running ? $t('plugin_headscale_admin.running') : $t('plugin_headscale_admin.not_running') }}</span>
          </div>
          <div v-if="status.version" class="text-medium-emphasis">
            {{ $t('plugin_headscale_admin.version') }} {{ status.version }}
          </div>
          <v-spacer />
          <v-btn size="small" variant="tonal" color="secondary" :loading="refreshing" @click="refreshAll">
            <v-icon start>mdi-refresh</v-icon>
            {{ $t('plugin_headscale_admin.refresh') }}
          </v-btn>
        </v-card-text>
      </v-card>

      <v-alert v-if="!status.container" type="info" variant="tonal" class="mb-4">
        {{ $t('plugin_headscale_admin.no_container_hint') }}
      </v-alert>
      <v-alert v-else-if="!status.installed" type="warning" variant="tonal" class="mb-4">
        {{ $t('plugin_headscale_admin.container_not_found', { name: status.container }) }}
      </v-alert>
      <v-alert v-else-if="!status.running" type="warning" variant="tonal" class="mb-4">
        {{ $t('plugin_headscale_admin.container_not_running') }}
      </v-alert>

      <v-card class="pa-0">
        <v-tabs v-model="tab" color="primary" class="px-2">
          <v-tab value="users">{{ $t('plugin_headscale_admin.tab_users') }}</v-tab>
          <v-tab value="nodes">{{ $t('plugin_headscale_admin.tab_nodes') }}</v-tab>
          <v-tab value="routes">{{ $t('plugin_headscale_admin.tab_routes') }}</v-tab>
          <v-tab value="policy">{{ $t('plugin_headscale_admin.tab_policy') }}</v-tab>
          <v-tab value="settings">{{ $t('plugin_headscale_admin.tab_settings') }}</v-tab>
        </v-tabs>
        <v-divider />

        <v-window v-model="tab" :touch="false">
          <v-window-item value="users">
            <v-card-text>
              <v-table v-if="users.length" density="comfortable">
                <thead>
                  <tr>
                    <th>{{ $t('plugin_headscale_admin.id') }}</th>
                    <th>{{ $t('plugin_headscale_admin.name') }}</th>
                    <th>{{ $t('plugin_headscale_admin.created') }}</th>
                    <th class="text-right">{{ $t('plugin_headscale_admin.actions') }}</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="u in users" :key="u.id">
                    <td>{{ u.id }}</td>
                    <td>{{ u.name }}</td>
                    <td>{{ formatDate(u.created_at) }}</td>
                    <td class="text-right">
                      <v-btn size="x-small" variant="text" @click="openRenameUser(u)">
                        <v-icon start size="small">mdi-pencil</v-icon>{{ $t('plugin_headscale_admin.rename') }}
                      </v-btn>
                      <v-btn size="x-small" variant="text" color="error"
                        @click="confirmAction($t('plugin_headscale_admin.confirm_delete_user', { name: u.name }), ['user_delete', String(u.name)], loadUsers)">
                        <v-icon start size="small">mdi-delete</v-icon>{{ $t('plugin_headscale_admin.delete') }}
                      </v-btn>
                    </td>
                  </tr>
                </tbody>
              </v-table>
              <p v-else class="text-medium-emphasis">{{ $t('plugin_headscale_admin.users_none') }}</p>

              <v-divider class="my-4" />
              <v-btn color="primary" variant="tonal" :disabled="!status.running" @click="dialogs.createUser = true">
                <v-icon start>mdi-account-plus</v-icon>{{ $t('plugin_headscale_admin.create_user') }}
              </v-btn>
            </v-card-text>
          </v-window-item>

          <v-window-item value="nodes">
            <v-card-text>
              <v-table v-if="nodes.length" density="comfortable">
                <thead>
                  <tr>
                    <th>{{ $t('plugin_headscale_admin.id') }}</th>
                    <th>{{ $t('plugin_headscale_admin.hostname') }}</th>
                    <th>{{ $t('plugin_headscale_admin.name') }}</th>
                    <th>{{ $t('plugin_headscale_admin.user') }}</th>
                    <th>{{ $t('plugin_headscale_admin.ip_addresses') }}</th>
                    <th>{{ $t('plugin_headscale_admin.tags') }}</th>
                    <th>{{ $t('plugin_headscale_admin.last_seen') }}</th>
                    <th>{{ $t('plugin_headscale_admin.connected') }}</th>
                    <th class="text-right">{{ $t('plugin_headscale_admin.actions') }}</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="n in nodes" :key="n.id">
                    <td>{{ n.id }}</td>
                    <td>{{ n.name }}</td>
                    <td>{{ n.given_name }}</td>
                    <td>{{ n.user && n.user.name }}</td>
                    <td style="line-height: 1.3">
                      <div v-for="ip in (n.ip_addresses || [])" :key="ip">{{ ip }}</div>
                    </td>
                    <td>
                      <template v-if="(n.valid_tags || []).length">
                        <v-chip v-for="t in n.valid_tags" :key="t" size="x-small" class="ma-1">{{ t }}</v-chip>
                      </template>
                      <span v-else>-</span>
                    </td>
                    <td style="white-space: nowrap">{{ formatDate(n.last_seen) }}</td>
                    <td style="white-space: nowrap">
                      <v-icon :color="n.online ? 'green' : 'red'" size="small" class="mr-1">mdi-circle</v-icon>
                      {{ n.online ? $t('plugin_headscale_admin.connected') : $t('plugin_headscale_admin.offline') }}
                    </td>
                    <td class="text-right" style="white-space: nowrap">
                      <v-btn size="x-small" variant="text" icon="mdi-pencil" :title="$t('plugin_headscale_admin.rename')" @click="openRenameNode(n)" />
                      <v-btn size="x-small" variant="text" icon="mdi-tag-plus" :title="$t('plugin_headscale_admin.add_tag')" @click="openTagNode(n)" />
                      <v-btn size="x-small" variant="text" icon="mdi-account-switch" :title="$t('plugin_headscale_admin.move')" @click="openMoveNode(n)" />
                      <v-btn size="x-small" variant="text" icon="mdi-clock-alert" color="warning" :title="$t('plugin_headscale_admin.expire')"
                        @click="confirmAction($t('plugin_headscale_admin.confirm_expire_node', { name: n.given_name }), ['node_expire', String(n.id)], loadNodes)" />
                      <v-btn size="x-small" variant="text" icon="mdi-delete" color="error" :title="$t('plugin_headscale_admin.delete')"
                        @click="confirmAction($t('plugin_headscale_admin.confirm_delete_node', { name: n.given_name }), ['node_delete', String(n.id)], loadNodes)" />
                    </td>
                  </tr>
                </tbody>
              </v-table>
              <p v-else class="text-medium-emphasis">{{ $t('plugin_headscale_admin.nodes_none') }}</p>

              <v-divider class="my-4" />
              <v-btn color="primary" variant="tonal" :disabled="!status.running || !users.length" @click="openRegisterNode">
                <v-icon start>mdi-plus</v-icon>{{ $t('plugin_headscale_admin.register_node') }}
              </v-btn>
            </v-card-text>
          </v-window-item>

          <v-window-item value="routes">
            <v-card-text>
              <v-table v-if="routesMode === 'old' && routesOld.length" density="comfortable">
                <thead>
                  <tr>
                    <th>{{ $t('plugin_headscale_admin.id') }}</th>
                    <th>{{ $t('plugin_headscale_admin.name') }}</th>
                    <th>{{ $t('plugin_headscale_admin.prefix') }}</th>
                    <th>{{ $t('plugin_headscale_admin.advertised') }}</th>
                    <th>{{ $t('plugin_headscale_admin.enabled') }}</th>
                    <th class="text-right">{{ $t('plugin_headscale_admin.actions') }}</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="r in routesOld" :key="r.id">
                    <td>{{ r.id }}</td>
                    <td>{{ r.node && r.node.name }}</td>
                    <td>{{ r.prefix }}</td>
                    <td>{{ r.advertised ? 'true' : 'false' }}</td>
                    <td :class="r.enabled ? 'text-green' : 'text-red'">{{ r.enabled ? 'true' : 'false' }}</td>
                    <td class="text-right" style="white-space: nowrap">
                      <v-btn v-if="r.enabled" size="x-small" variant="text" color="warning"
                        @click="runAction(['route_disable_old', String(r.id)], loadRoutes)">{{ $t('plugin_headscale_admin.disable') }}</v-btn>
                      <v-btn v-else size="x-small" variant="text" color="success"
                        @click="runAction(['route_enable_old', String(r.id)], loadRoutes)">{{ $t('plugin_headscale_admin.enable') }}</v-btn>
                      <v-btn size="x-small" variant="text" color="error"
                        @click="confirmAction($t('plugin_headscale_admin.confirm_delete_route', { name: (r.node && r.node.name) || r.id }), ['route_delete_old', String(r.id)], loadRoutes)">{{ $t('plugin_headscale_admin.delete') }}</v-btn>
                    </td>
                  </tr>
                </tbody>
              </v-table>

              <v-table v-else-if="routesMode === 'new' && newRouteNodes.length" density="comfortable">
                <thead>
                  <tr>
                    <th>{{ $t('plugin_headscale_admin.id') }}</th>
                    <th>{{ $t('plugin_headscale_admin.name') }}</th>
                    <th>{{ $t('plugin_headscale_admin.approved') }}</th>
                    <th>{{ $t('plugin_headscale_admin.available') }}</th>
                    <th>{{ $t('plugin_headscale_admin.serving') }}</th>
                    <th class="text-right">{{ $t('plugin_headscale_admin.actions') }}</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="n in newRouteNodes" :key="n.id">
                    <td>{{ n.id }}</td>
                    <td>{{ n.given_name || n.name }}</td>
                    <td style="line-height: 1.3">
                      <template v-if="(n.approved_routes || []).length">
                        <div v-for="r in n.approved_routes" :key="r" class="text-green">{{ r }}</div>
                      </template>
                      <span v-else class="text-red">-</span>
                    </td>
                    <td style="line-height: 1.3">
                      <div v-for="r in (n.available_routes || [])" :key="r">{{ r }}</div>
                    </td>
                    <td style="line-height: 1.3">
                      <template v-if="(n.subnet_routes || []).length">
                        <div v-for="r in n.subnet_routes" :key="r">{{ r }}</div>
                      </template>
                      <span v-else>-</span>
                    </td>
                    <td class="text-right" style="white-space: nowrap">
                      <v-btn v-if="(n.approved_routes || []).length" size="x-small" variant="text" color="warning"
                        @click="runAction(['route_disable_new', String(n.id)], refreshRoutes)">{{ $t('plugin_headscale_admin.disable') }}</v-btn>
                      <v-btn v-else size="x-small" variant="text" color="success"
                        @click="runAction(['route_approve_new', String(n.id), (n.available_routes || []).join(',')], refreshRoutes)">{{ $t('plugin_headscale_admin.enable') }}</v-btn>
                    </td>
                  </tr>
                </tbody>
              </v-table>

              <p v-else class="text-medium-emphasis">{{ $t('plugin_headscale_admin.routes_none') }}</p>
            </v-card-text>
          </v-window-item>

          <v-window-item value="policy">
            <v-card-text>
              <p class="text-medium-emphasis mb-2">{{ $t('plugin_headscale_admin.policy_hint') }}</p>
              <pre v-if="policy && policy.trim()" class="policy-box">{{ policy }}</pre>
              <p v-else class="text-medium-emphasis">{{ $t('plugin_headscale_admin.policy_none') }}</p>
            </v-card-text>
          </v-window-item>

          <v-window-item value="settings">
            <v-card-text>
              <v-select
                v-model="settings.container"
                :items="containers"
                item-title="name"
                item-value="name"
                :label="$t('plugin_headscale_admin.settings_container')"
                :hint="$t('plugin_headscale_admin.settings_container_hint')"
                persistent-hint
                :no-data-text="$t('plugin_headscale_admin.no_containers')"
                style="max-width: 420px"
              />
              <div class="d-flex ga-2 mt-4">
                <v-btn color="primary" :loading="saving" @click="saveSettings">
                  <v-icon start>mdi-content-save</v-icon>{{ $t('plugin_headscale_admin.save_settings') }}
                </v-btn>
                <v-btn v-if="settings.container" variant="tonal" color="secondary"
                  @click="runAction(['restart_container'], refreshAll)">
                  <v-icon start>mdi-restart</v-icon>{{ $t('plugin_headscale_admin.restart_container') }}
                </v-btn>
              </div>
            </v-card-text>
          </v-window-item>
        </v-window>
      </v-card>
    </div>

    <v-dialog v-model="dialogs.createUser" max-width="420">
      <v-card>
        <v-card-title>{{ $t('plugin_headscale_admin.create_user') }}</v-card-title>
        <v-card-text>
          <v-text-field v-model="forms.userName" :label="$t('plugin_headscale_admin.username')" autofocus />
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn variant="text" @click="dialogs.createUser = false">{{ $t('plugin_headscale_admin.cancel') }}</v-btn>
          <v-btn color="primary" :disabled="!sanitize(forms.userName)"
            @click="runAction(['user_create', sanitize(forms.userName)], loadUsers, () => dialogs.createUser = false)">
            {{ $t('plugin_headscale_admin.create') }}
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <v-dialog v-model="dialogs.renameUser" max-width="420">
      <v-card>
        <v-card-title>{{ $t('plugin_headscale_admin.rename_user') }}</v-card-title>
        <v-card-text>
          <v-text-field v-model="forms.newUserName" :label="$t('plugin_headscale_admin.new_username')" autofocus />
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn variant="text" @click="dialogs.renameUser = false">{{ $t('plugin_headscale_admin.cancel') }}</v-btn>
          <v-btn color="primary" :disabled="!sanitize(forms.newUserName)"
            @click="runAction(['user_rename', String(forms.target.id), sanitize(forms.newUserName)], loadUsers, () => dialogs.renameUser = false)">
            {{ $t('plugin_headscale_admin.rename') }}
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <v-dialog v-model="dialogs.registerNode" max-width="460">
      <v-card>
        <v-card-title>{{ $t('plugin_headscale_admin.register_node') }}</v-card-title>
        <v-card-text>
          <v-select v-model="forms.nodeUser" :items="users" item-title="name" item-value="name"
            :label="$t('plugin_headscale_admin.user')" />
          <v-text-field v-model="forms.regKey" :label="$t('plugin_headscale_admin.registration_key')" class="mt-2" />
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn variant="text" @click="dialogs.registerNode = false">{{ $t('plugin_headscale_admin.cancel') }}</v-btn>
          <v-btn color="primary" :disabled="!forms.nodeUser || !forms.regKey"
            @click="runAction(['node_register', String(forms.nodeUser), String(forms.regKey)], loadNodes, () => dialogs.registerNode = false)">
            {{ $t('plugin_headscale_admin.register') }}
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <v-dialog v-model="dialogs.renameNode" max-width="420">
      <v-card>
        <v-card-title>{{ $t('plugin_headscale_admin.rename_node') }}</v-card-title>
        <v-card-text>
          <v-text-field v-model="forms.newNodeName" :label="$t('plugin_headscale_admin.new_node_name')" autofocus />
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn variant="text" @click="dialogs.renameNode = false">{{ $t('plugin_headscale_admin.cancel') }}</v-btn>
          <v-btn color="primary" :disabled="!sanitize(forms.newNodeName)"
            @click="runAction(['node_rename', String(forms.target.id), sanitize(forms.newNodeName)], loadNodes, () => dialogs.renameNode = false)">
            {{ $t('plugin_headscale_admin.rename') }}
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <v-dialog v-model="dialogs.tagNode" max-width="420">
      <v-card>
        <v-card-title>{{ $t('plugin_headscale_admin.add_tag') }}</v-card-title>
        <v-card-text>
          <v-text-field v-model="forms.nodeTag" :placeholder="$t('plugin_headscale_admin.tag_placeholder')"
            :label="$t('plugin_headscale_admin.tags')" autofocus />
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn variant="text" @click="dialogs.tagNode = false">{{ $t('plugin_headscale_admin.cancel') }}</v-btn>
          <v-btn color="primary" :disabled="!sanitizeTag(forms.nodeTag)"
            @click="runAction(['node_addtag', String(forms.target.id), sanitizeTag(forms.nodeTag)], loadNodes, () => dialogs.tagNode = false)">
            {{ $t('plugin_headscale_admin.add') }}
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <v-dialog v-model="dialogs.moveNode" max-width="420">
      <v-card>
        <v-card-title>{{ $t('plugin_headscale_admin.move_node') }}</v-card-title>
        <v-card-text>
          <v-select v-model="forms.targetUser" :items="users" item-title="name" return-object
            :label="$t('plugin_headscale_admin.target_user')" />
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn variant="text" @click="dialogs.moveNode = false">{{ $t('plugin_headscale_admin.cancel') }}</v-btn>
          <v-btn color="primary" :disabled="!forms.targetUser"
            @click="runAction(['node_move', String(forms.target.id), String(forms.targetUser.id), String(forms.targetUser.name)], loadNodes, () => dialogs.moveNode = false)">
            {{ $t('plugin_headscale_admin.move') }}
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <v-dialog v-model="dialogs.confirm" max-width="420">
      <v-card>
        <v-card-text class="pt-4">{{ confirmState.message }}</v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn variant="text" @click="dialogs.confirm = false">{{ $t('plugin_headscale_admin.cancel') }}</v-btn>
          <v-btn color="error" @click="acceptConfirm">{{ $t('plugin_headscale_admin.delete') }}</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <v-snackbar v-model="snackbar.show" :timeout="3000" :color="snackbar.color">{{ snackbar.text }}</v-snackbar>

    <v-overlay :model-value="busy" class="align-center justify-center" persistent>
      <v-progress-circular color="primary" size="64" indeterminate />
    </v-overlay>
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted } from 'vue';

const PLUGIN_NAME = 'headscale-admin';
const DOCKER_BASE = '/api/v1/docker';

const loading = ref(true);
const busy = ref(false);
const refreshing = ref(false);
const saving = ref(false);
const tab = ref('users');

const status = reactive({ container: '', installed: false, running: false, version: '' });
const settings = reactive({ container: '' });
const containers = ref([]);

const users = ref([]);
const nodes = ref([]);
const routesMode = ref('new');
const routesOld = ref([]);
const policy = ref('');

const dialogs = reactive({
  createUser: false, renameUser: false,
  registerNode: false, renameNode: false, tagNode: false, moveNode: false,
  confirm: false,
});
const forms = reactive({
  target: {},
  userName: '', newUserName: '',
  nodeUser: null, regKey: '',
  newNodeName: '', nodeTag: '', targetUser: null,
});
const confirmState = reactive({ message: '', args: null, after: null });
const snackbar = reactive({ show: false, text: '', color: 'success' });

const newRouteNodes = computed(() =>
  nodes.value.filter(n => (n.available_routes || []).length > 0)
);

const getAuthHeaders = () => ({ Authorization: 'Bearer ' + localStorage.getItem('authToken') });

const notify = (text, color = 'success') => {
  snackbar.text = text;
  snackbar.color = color;
  snackbar.show = true;
};

const formatDate = (val) => {
  if (!val) return 'N/A';
  let ms;
  if (typeof val === 'object') {
    if (val.seconds == null) return 'N/A';
    ms = Number(val.seconds) * 1000;
  } else {
    ms = new Date(val).getTime();
  }
  if (!ms || isNaN(ms)) return 'N/A';
  return new Date(ms).toLocaleString();
};

const sanitize = (s) => (s || '').replace(/[^a-zA-Z0-9-_.]/g, '').trim();
const sanitizeTag = (s) => {
  const t = (s || '').replace(/[^a-zA-Z0-9-_.:]/g, '').trim();
  return t.startsWith('tag:') && t.length > 4 ? t : '';
};

const tryParse = (str) => {
  if (typeof str !== 'string') return null;
  const trimmed = str.trim();
  if (!trimmed) return null;
  try { return JSON.parse(trimmed); } catch { return null; }
};

function dockerFetch(path, options = {}) {
  return fetch(DOCKER_BASE + path, {
    ...options,
    headers: { ...getAuthHeaders(), 'Content-Type': 'application/json', ...(options.headers || {}) },
  });
}

function demux(buffer) {
  const bytes = new Uint8Array(buffer);
  const view = new DataView(buffer);
  const decoder = new TextDecoder();
  let offset = 0;
  let stdout = '';
  let stderr = '';
  while (offset + 8 <= bytes.length) {
    const type = bytes[offset];
    const size = view.getUint32(offset + 4, false);
    const start = offset + 8;
    const end = start + size;
    if (end > bytes.length) break;
    const chunk = decoder.decode(bytes.slice(start, end));
    if (type === 2) stderr += chunk; else stdout += chunk;
    offset = end;
  }
  if (!stdout && !stderr && bytes.length) stdout = decoder.decode(bytes);
  return { stdout, stderr };
}

async function dockerExec(cmd) {
  const container = status.container || settings.container;
  if (!container) throw new Error('No container configured');

  const createRes = await dockerFetch(`/containers/${encodeURIComponent(container)}/exec`, {
    method: 'POST',
    body: JSON.stringify({ AttachStdout: true, AttachStderr: true, Tty: false, Cmd: cmd }),
  });
  const createText = await createRes.text();
  if (!createRes.ok) throw new Error(createText || `exec create failed (${createRes.status})`);
  const execId = JSON.parse(createText).Id;

  const startRes = await dockerFetch(`/exec/${execId}/start`, {
    method: 'POST',
    body: JSON.stringify({ Detach: false, Tty: false }),
  });
  const buf = await startRes.arrayBuffer();
  const { stdout, stderr } = demux(buf);

  let exitCode = 0;
  try {
    const insp = await dockerFetch(`/exec/${execId}/json`);
    if (insp.ok) {
      const data = await insp.json();
      exitCode = typeof data.ExitCode === 'number' ? data.ExitCode : 0;
    }
  } catch { /* ignore */ }

  return { stdout, stderr, exitCode };
}

function buildCmd(args) {
  const a = args.slice(1);
  switch (args[0]) {
    case 'user_create': return ['headscale', 'users', 'create', a[0]];
    case 'user_rename': return ['headscale', 'users', 'rename', '--force', '--identifier', a[0], '--new-name', a[1]];
    case 'user_delete': return ['headscale', 'users', 'destroy', '--force', '--name', a[0]];
    case 'node_register': return ['headscale', 'nodes', 'register', '--user', a[0], '--key', a[1]];
    case 'node_rename': return ['headscale', 'nodes', 'rename', '--force', '--identifier', a[0], a[1]];
    case 'node_addtag': return ['headscale', 'nodes', 'tag', '--force', '--identifier', a[0], '--tags', a[1]];
    case 'node_expire': return ['headscale', 'nodes', 'expire', '--force', '--identifier', a[0]];
    case 'node_delete': return ['headscale', 'nodes', 'delete', '--force', '--identifier', a[0]];
    case 'route_enable_old': return ['headscale', 'routes', 'enable', '--force', '--route', a[0]];
    case 'route_disable_old': return ['headscale', 'routes', 'disable', '--force', '--route', a[0]];
    case 'route_delete_old': return ['headscale', 'routes', 'delete', '--force', '--route', a[0]];
    case 'route_approve_new': return ['headscale', 'nodes', 'approve-routes', '--force', '--identifier', a[0], '--routes', a[1]];
    case 'route_disable_new': return ['headscale', 'nodes', 'approve-routes', '--force', '--identifier', a[0], '--routes', ''];
    default: return null;
  }
}

async function loadStatus() {
  status.container = settings.container;
  status.installed = false;
  status.running = false;
  status.version = '';
  if (!settings.container) return;
  try {
    const res = await dockerFetch(`/containers/${encodeURIComponent(settings.container)}/json`);
    if (res.status === 404) return;
    if (res.ok) {
      const info = await res.json();
      status.installed = true;
      status.running = !!(info.State && info.State.Running);
      if (status.running) {
        try {
          const v = await dockerExec(['headscale', 'version']);
          status.version = (v.stdout || '').trim().split('\n')[0].replace(/"/g, '');
        } catch { /* ignore */ }
      }
    }
  } catch { /* ignore */ }
}

async function loadUsers() {
  try {
    const r = await dockerExec(['headscale', '-o', 'json', 'users', 'list']);
    const arr = tryParse(r.stdout);
    users.value = Array.isArray(arr) ? arr : [];
  } catch { users.value = []; }
}

async function loadNodes() {
  try {
    const r = await dockerExec(['headscale', '-o', 'json', 'nodes', 'list']);
    const arr = tryParse(r.stdout);
    nodes.value = Array.isArray(arr) ? arr : [];
  } catch { nodes.value = []; }
}

async function loadRoutes() {
  try {
    const r = await dockerExec(['headscale', '-o', 'json', 'routes', 'list']);
    const arr = tryParse(r.stdout);
    if (r.exitCode === 0 && Array.isArray(arr)) {
      routesMode.value = 'old';
      routesOld.value = arr;
      return;
    }
  } catch { /* ignore */ }
  routesMode.value = 'new';
  routesOld.value = [];
}

async function refreshRoutes() {
  await loadNodes();
  await loadRoutes();
}

async function loadPolicy() {
  try {
    const r = await dockerExec(['headscale', 'policy', 'get']);
    policy.value = (r.stdout || '').trim();
  } catch { policy.value = ''; }
}

async function loadContainers() {
  try {
    const res = await fetch('/api/v1/docker/mos/containers', { headers: getAuthHeaders() });
    if (res.ok) {
      const data = await res.json();
      containers.value = Array.isArray(data) ? data : [];
    }
  } catch { containers.value = []; }
}

async function loadSettings() {
  try {
    const res = await fetch(`/api/v1/mos/plugins/settings/${PLUGIN_NAME}`, { headers: getAuthHeaders() });
    if (res.ok) {
      const data = await res.json();
      if (data && typeof data.container === 'string') settings.container = data.container;
    }
  } catch { /* ignore */ }
}

async function persistContainer() {
  await fetch(`/api/v1/mos/plugins/settings/${PLUGIN_NAME}`, {
    method: 'POST',
    headers: { ...getAuthHeaders(), 'Content-Type': 'application/json' },
    body: JSON.stringify({ container: settings.container }),
  });
}

async function autodetectContainer() {
  try {
    const res = await dockerFetch('/containers/json?all=1');
    if (!res.ok) return;
    const list = await res.json();
    const match = (Array.isArray(list) ? list : []).find(c => (c.Image || '').toLowerCase().includes('headscale'));
    if (match) {
      const name = ((match.Names && match.Names[0]) || '').replace(/^\//, '');
      if (name) {
        settings.container = name;
        await persistContainer();
      }
    }
  } catch { /* ignore */ }
}

async function saveSettings() {
  saving.value = true;
  try {
    await persistContainer();
    notify('OK');
    await refreshAll();
  } catch {
    notify('Error saving settings', 'error');
  } finally {
    saving.value = false;
  }
}

async function refreshAll() {
  refreshing.value = true;
  try {
    await loadStatus();
    if (status.running) {
      await Promise.all([loadUsers(), loadNodes(), loadRoutes(), loadPolicy()]);
    } else {
      users.value = []; nodes.value = []; routesOld.value = []; policy.value = '';
    }
  } finally {
    refreshing.value = false;
  }
}

async function runAction(args, after = null, onDone = null) {
  busy.value = true;
  try {
    const action = args[0];
    if (action === 'restart_container') {
      const res = await dockerFetch(`/containers/${encodeURIComponent(settings.container)}/restart`, { method: 'POST' });
      if (!res.ok) notify('Restart failed', 'error');
    } else if (action === 'node_move') {
      let r = await dockerExec(['headscale', 'nodes', 'move', '--force', '--identifier', args[1], '--user', args[2]]);
      if (r.exitCode !== 0) {
        r = await dockerExec(['headscale', 'nodes', 'move', '--force', '--identifier', args[1], '--user', args[3]]);
      }
      if (r.exitCode !== 0) notify(r.stderr || 'Move failed', 'error');
    } else {
      const cmd = buildCmd(args);
      if (cmd) {
        const r = await dockerExec(cmd);
        if (r.exitCode !== 0) notify((r.stderr || '').trim() || 'Action failed', 'error');
      }
    }
    if (after) await after();
  } catch (e) {
    notify('Action failed', 'error');
  } finally {
    busy.value = false;
    if (onDone) onDone();
  }
}

function confirmAction(message, args, after) {
  confirmState.message = message;
  confirmState.args = args;
  confirmState.after = after;
  dialogs.confirm = true;
}

async function acceptConfirm() {
  dialogs.confirm = false;
  await runAction(confirmState.args, confirmState.after);
}

function openRenameUser(u) {
  forms.target = u;
  forms.newUserName = '';
  dialogs.renameUser = true;
}
function openRegisterNode() {
  forms.nodeUser = users.value.length ? users.value[0].name : null;
  forms.regKey = '';
  dialogs.registerNode = true;
}
function openRenameNode(n) {
  forms.target = n;
  forms.newNodeName = '';
  dialogs.renameNode = true;
}
function openTagNode(n) {
  forms.target = n;
  forms.nodeTag = 'tag:';
  dialogs.tagNode = true;
}
function openMoveNode(n) {
  forms.target = n;
  forms.targetUser = null;
  dialogs.moveNode = true;
}

onMounted(async () => {
  try {
    await loadSettings();
    await loadContainers();
    if (!settings.container) await autodetectContainer();
    await refreshAll();
  } finally {
    loading.value = false;
  }
});
</script>

<style scoped>
.policy-box {
  background: #1e1e1e;
  color: #d4d4d4;
  padding: 16px;
  border-radius: 8px;
  overflow: auto;
  max-height: 70vh;
  font-family: monospace;
  font-size: 13px;
  white-space: pre-wrap;
  word-break: break-word;
}
.text-green { color: #4caf50; }
.text-red { color: #f44336; }
</style>
