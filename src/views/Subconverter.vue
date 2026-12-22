<template>
  <div class="min-h-screen bg-background text-foreground flex flex-col">
    <a
      href="#workspace"
      class="sr-only focus:not-sr-only focus:fixed focus:top-3 focus:left-4 focus:z-50 focus:rounded-md focus:border focus:bg-card focus:px-3.5 focus:py-2 focus:text-sm focus:font-medium focus:shadow-md"
    >
      跳转到订阅配置
    </a>

    <header class="sticky top-0 z-30 border-b border-border/80 bg-background/85 backdrop-blur-md">
      <div class="mx-auto flex h-14 max-w-6xl items-center justify-between gap-4 px-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-3 min-w-0">
          <a
            :href="homeUrl"
            aria-label="Subweb 首页"
            class="flex items-center gap-2.5 text-foreground transition-opacity hover:opacity-85"
          >
            <span class="flex size-8 items-center justify-center rounded-lg bg-primary text-primary-foreground shadow-xs">
              <ArrowLeftRight class="size-4" :stroke-width="2.2" />
            </span>
            <span class="text-base font-semibold tracking-tight">Subweb</span>
          </a>
          <UiBadge
            v-if="backendVersion"
            variant="outline"
            class="hidden sm:inline-flex gap-1.5 font-mono text-[11px] font-normal text-muted-foreground"
          >
            <span class="size-1.5 rounded-full bg-emerald-500" />
            {{ backendVersion }}
          </UiBadge>
        </div>

        <nav class="flex items-center gap-1" aria-label="顶部导航">
          <UiButton variant="ghost" size="sm" class="text-muted-foreground hover:text-foreground" as-child>
            <a :href="constants.DOC_ADVANCED" target="_blank" rel="noopener noreferrer">
              <BookOpen class="size-4" />
              <span class="hidden sm:inline">使用文档</span>
              <ArrowUpRight class="size-3.5 opacity-60" />
            </a>
          </UiButton>
          <UiSeparator orientation="vertical" class="mx-1 h-4" />
          <UiButton
            variant="ghost"
            size="icon-sm"
            class="text-muted-foreground hover:text-foreground"
            :aria-label="isDark ? '切换浅色主题' : '切换深色主题'"
            @click="toggleTheme"
          >
            <Sun v-if="isDark" class="size-4" />
            <Moon v-else class="size-4" />
          </UiButton>
          <UiButton variant="ghost" size="icon-sm" class="text-muted-foreground hover:text-foreground" as-child>
            <a :href="constants.PROJECT" target="_blank" rel="noopener noreferrer" aria-label="GitHub 项目">
              <Github class="size-4" />
            </a>
          </UiButton>
        </nav>
      </div>
    </header>

    <main id="workspace" class="mx-auto w-full max-w-6xl flex-1 px-4 py-7 sm:px-6 sm:py-9 lg:px-8">
      <Tabs v-model="advanced" class="gap-6">
        <div class="flex flex-col gap-4 sm:flex-row sm:items-end sm:justify-between">
          <div class="space-y-1">
            <h1 class="text-2xl font-semibold tracking-tight text-foreground sm:text-[26px]">
              订阅转换
            </h1>
            <p class="text-sm text-muted-foreground">
              合并多条订阅与节点链接，自定义分流规则并生成适配 {{ clientCount }} 种客户端的专属配置。
            </p>
          </div>

          <TabsList aria-label="转换模式" class="h-9 self-start sm:self-auto">
            <TabsTrigger
              value="1"
              class="px-3.5 text-xs text-muted-foreground data-[state=active]:bg-card data-[state=active]:text-foreground dark:data-[state=active]:bg-card sm:text-sm"
            >
              <Zap class="size-3.5" />
              基础模式
            </TabsTrigger>
            <TabsTrigger
              value="2"
              class="px-3.5 text-xs text-muted-foreground data-[state=active]:bg-card data-[state=active]:text-foreground dark:data-[state=active]:bg-card sm:text-sm"
            >
              <SlidersHorizontal class="size-3.5" />
              进阶模式
            </TabsTrigger>
          </TabsList>
        </div>

        <TabsContent :value="advanced" class="mt-0">
          <div class="grid grid-cols-1 items-start gap-6 lg:grid-cols-12">
            <!-- Left column: Inputs & configuration -->
            <div class="min-w-0 space-y-6 lg:col-span-7 xl:col-span-8">
              <!-- Card 1: Source subscriptions -->
              <UiCard class="gap-5 py-5 sm:py-6">
                <CardHeader class="px-5 sm:px-6">
                  <CardTitle class="text-base">订阅链接</CardTitle>
                  <CardDescription>
                    粘贴单条或多条订阅地址，也支持直接输入节点链接
                  </CardDescription>
                  <CardAction>
                    <UiBadge
                      :variant="sourceCount > 0 ? 'secondary' : 'outline'"
                      class="font-mono tabular-nums"
                    >
                      <span
                        class="size-1.5 rounded-full"
                        :class="sourceCount > 0 ? 'bg-emerald-500' : 'bg-muted-foreground/50'"
                      />
                      {{ sourceCount > 0 ? `${sourceCount} 条链接` : '未填写' }}
                    </UiBadge>
                  </CardAction>
                </CardHeader>

                <CardContent class="space-y-3 px-5 sm:px-6">
                  <div class="relative">
                    <UiLabel for="source-url" class="sr-only">订阅链接</UiLabel>
                    <UiTextarea
                      id="source-url"
                      v-model="form.sourceSubUrl"
                      rows="5"
                      spellcheck="false"
                      placeholder="https://example.com/subscribe?token=...&#10;vmess://... 或多条链接每行一条"
                      class="field-sizing-fixed min-h-36 resize-y bg-muted/30 pr-10 font-mono text-xs leading-relaxed transition-colors focus-visible:bg-background dark:focus-visible:bg-input/40"
                      @blur="saveSubUrl"
                    />
                    <UiButton
                      v-if="form.sourceSubUrl"
                      variant="ghost"
                      size="icon-xs"
                      aria-label="清空订阅链接"
                      class="absolute top-2.5 right-2.5 text-muted-foreground hover:text-foreground"
                      @click="clearSource"
                    >
                      <X class="size-3.5" />
                    </UiButton>
                  </div>

                  <div class="flex flex-col gap-3 pt-1 sm:flex-row sm:items-center sm:justify-between">
                    <p class="flex items-center gap-1.5 text-xs text-muted-foreground">
                      <Info class="size-3.5 shrink-0" />
                      <span>
                        支持订阅及 SS / SSR / VMess 等节点链接，多条请用换行或
                        <code class="rounded bg-muted px-1 py-0.5 font-mono text-[11px] text-foreground">|</code>
                        分隔
                      </span>
                    </p>
                    <div class="flex shrink-0 items-center gap-2">
                      <UiButton variant="outline" size="sm" @click="dialogLoadConfigVisible = true">
                        <Link2 class="size-3.5" />
                        从 URL 解析
                      </UiButton>
                      <UiButton variant="outline" size="sm" @click="dialogUploadConfigVisible = true">
                        <Upload class="size-3.5" />
                        上传配置
                      </UiButton>
                    </div>
                  </div>
                </CardContent>
              </UiCard>

              <!-- Card 2: Conversion settings -->
              <UiCard class="gap-5 py-5 sm:py-6">
                <CardHeader class="px-5 sm:px-6">
                  <CardTitle class="text-base">转换配置</CardTitle>
                  <CardDescription>
                    选择目标客户端，按需自定义规则、后端和转换参数
                  </CardDescription>
                  <CardAction>
                    <UiBadge variant="outline" class="hidden sm:inline-flex text-muted-foreground font-normal">
                      {{ advanced === '2' ? '进阶配置' : '默认配置' }}
                    </UiBadge>
                  </CardAction>
                </CardHeader>

                <CardContent class="space-y-5 px-5 sm:px-6">
                  <div
                    class="grid grid-cols-1 gap-4"
                    :class="{ 'sm:grid-cols-2': advanced === '2' }"
                  >
                    <div class="space-y-2 min-w-0">
                      <UiLabel for="client-type">
                        目标客户端
                        <span class="text-destructive">*</span>
                      </UiLabel>
                      <UiSelect v-model="form.clientType">
                        <SelectTrigger id="client-type" class="w-full data-[size=default]:h-10">
                          <span class="flex min-w-0 flex-1 items-center gap-2 overflow-hidden">
                            <Monitor class="size-4 shrink-0 text-muted-foreground" />
                            <SelectValue placeholder="选择客户端" class="truncate" />
                          </span>
                        </SelectTrigger>
                        <SelectContent>
                          <SelectItem
                            v-for="(value, label) in options.clientTypes"
                            :key="label"
                            :value="value"
                          >
                            {{ label }}
                          </SelectItem>
                        </SelectContent>
                      </UiSelect>
                    </div>

                    <div v-if="advanced === '2'" class="space-y-2 min-w-0">
                      <div class="flex items-center justify-between gap-2">
                        <UiLabel for="remote-config">远程配置</UiLabel>
                        <a
                          :href="constants.REMOTE_CONFIG_SAMPLE"
                          target="_blank"
                          rel="noopener noreferrer"
                          class="inline-flex items-center gap-0.5 text-xs text-muted-foreground transition-colors hover:text-foreground"
                        >
                          配置示例
                          <ArrowUpRight class="size-3" />
                        </a>
                      </div>
                      <UiSelect :model-value="remoteSelection" @update:model-value="selectRemoteConfig">
                        <SelectTrigger id="remote-config" class="w-full data-[size=default]:h-10">
                          <span class="flex min-w-0 flex-1 items-center gap-2 overflow-hidden">
                            <FileSliders class="size-4 shrink-0 text-muted-foreground" />
                            <SelectValue placeholder="使用后端默认配置" class="truncate" />
                          </span>
                        </SelectTrigger>
                        <SelectContent>
                          <SelectItem value="__default__">使用后端默认配置</SelectItem>
                          <SelectItem value="__custom__">自定义配置链接</SelectItem>
                          <SelectGroup v-for="group in options.remoteConfig" :key="group.label">
                            <SelectLabel>{{ group.label }}</SelectLabel>
                            <SelectItem
                              v-for="item in group.options"
                              :key="item.value"
                              :value="item.value"
                            >
                              {{ item.label }}
                            </SelectItem>
                          </SelectGroup>
                        </SelectContent>
                      </UiSelect>
                    </div>
                  </div>

                  <template v-if="advanced === '2'">
                    <div v-if="remoteSelection === '__custom__'" class="space-y-2">
                      <UiLabel for="custom-config-url">自定义远程配置链接</UiLabel>
                      <UiInput
                        id="custom-config-url"
                        v-model="form.remoteConfig"
                        placeholder="https://example.com/config.ini"
                        spellcheck="false"
                        class="h-10 font-mono text-xs"
                      />
                    </div>

                    <div class="space-y-2">
                      <div class="flex items-center justify-between gap-2">
                        <UiLabel for="backend-url">转换后端</UiLabel>
                        <a
                          :href="constants.BACKEND_RELEASE"
                          target="_blank"
                          rel="noopener noreferrer"
                          class="inline-flex items-center gap-0.5 text-xs text-muted-foreground transition-colors hover:text-foreground"
                        >
                          自行搭建
                          <ArrowUpRight class="size-3" />
                        </a>
                      </div>
                      <div class="relative">
                        <Server class="pointer-events-none absolute top-1/2 left-3 size-4 -translate-y-1/2 text-muted-foreground" />
                        <UiInput
                          id="backend-url"
                          v-model="form.customBackend"
                          :placeholder="constants.DEFAULT_BACKEND"
                          list="backend-options"
                          spellcheck="false"
                          class="h-10 pl-9 pr-9 font-mono text-xs"
                        />
                        <UiButton
                          v-if="form.customBackend"
                          variant="ghost"
                          size="icon-xs"
                          aria-label="恢复默认后端"
                          class="absolute top-1/2 right-2 -translate-y-1/2 text-muted-foreground hover:text-foreground"
                          @click="form.customBackend = ''"
                        >
                          <X class="size-3.5" />
                        </UiButton>
                      </div>
                      <datalist id="backend-options">
                        <option :value="constants.DEFAULT_BACKEND">默认后端</option>
                      </datalist>
                      <p class="text-xs text-muted-foreground">
                        留空使用默认后端，也可填写你信任的自建转换服务地址。
                      </p>
                    </div>

                    <UiSeparator />

                    <div class="grid grid-cols-1 gap-3 sm:grid-cols-2">
                      <div class="flex items-center justify-between gap-3 rounded-lg border bg-muted/25 px-3.5 py-3 transition-colors hover:bg-muted/45">
                        <UiLabel for="emoji-switch" class="flex min-w-0 flex-1 cursor-pointer items-center gap-2.5">
                          <span class="flex size-8 shrink-0 items-center justify-center rounded-md border bg-background text-muted-foreground">
                            <Smile class="size-4" />
                          </span>
                          <span class="min-w-0 space-y-0.5">
                            <span class="block text-sm font-medium leading-tight">节点 Emoji</span>
                            <span class="block text-xs font-normal text-muted-foreground">在节点名前添加地区旗帜</span>
                          </span>
                        </UiLabel>
                        <UiSwitch id="emoji-switch" v-model="form.emoji" />
                      </div>

                      <div class="flex items-center justify-between gap-3 rounded-lg border bg-muted/25 px-3.5 py-3 transition-colors hover:bg-muted/45">
                        <UiLabel for="nodelist-switch" class="flex min-w-0 flex-1 cursor-pointer items-center gap-2.5">
                          <span class="flex size-8 shrink-0 items-center justify-center rounded-md border bg-background text-muted-foreground">
                            <List class="size-4" />
                          </span>
                          <span class="min-w-0 space-y-0.5">
                            <span class="block text-sm font-medium leading-tight">仅输出节点</span>
                            <span class="block text-xs font-normal text-muted-foreground">不生成策略组与分流规则</span>
                          </span>
                        </UiLabel>
                        <UiSwitch id="nodelist-switch" v-model="form.nodeList" />
                      </div>
                    </div>

                    <UiCollapsible v-model:open="advancedOpen" class="rounded-lg border bg-muted/15">
                      <CollapsibleTrigger as-child>
                        <button
                          type="button"
                          class="flex w-full items-center justify-between gap-3 rounded-lg px-4 py-3 text-left text-sm font-medium text-foreground transition-colors hover:bg-muted/40 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring/50"
                        >
                          <span class="flex items-center gap-2">
                            <SlidersHorizontal class="size-4 text-muted-foreground" />
                            <span>更多高级设置</span>
                            <UiBadge
                              v-if="advancedCustomCount > 0"
                              variant="secondary"
                              class="font-mono text-[11px] tabular-nums"
                            >
                              {{ advancedCustomCount }} 项已调整
                            </UiBadge>
                          </span>
                          <ChevronDown
                            class="size-4 shrink-0 text-muted-foreground transition-transform duration-200"
                            :class="{ 'rotate-180': advancedOpen }"
                          />
                        </button>
                      </CollapsibleTrigger>

                      <CollapsibleContent>
                        <div class="space-y-5 border-t px-4 pt-4 pb-5">
                          <div class="grid grid-cols-1 gap-4 sm:grid-cols-2">
                            <div class="space-y-2">
                              <UiLabel for="include">包含节点</UiLabel>
                              <UiInput
                                id="include"
                                v-model="form.includeRemarks"
                                placeholder="关键词或正则表达式"
                                class="h-9 bg-card text-sm"
                              />
                            </div>
                            <div class="space-y-2">
                              <UiLabel for="exclude">排除节点</UiLabel>
                              <UiInput
                                id="exclude"
                                v-model="form.excludeRemarks"
                                placeholder="关键词或正则表达式"
                                class="h-9 bg-card text-sm"
                              />
                            </div>
                          </div>

                          <div class="space-y-2">
                            <UiLabel for="filename">配置文件名</UiLabel>
                            <UiInput
                              id="filename"
                              v-model="form.filename"
                              placeholder="例如：my-subscription"
                              class="h-9 bg-card text-sm"
                            />
                          </div>

                          <UiSeparator />

                          <div class="space-y-3">
                            <p class="text-xs font-medium text-muted-foreground">转换选项</p>
                            <div class="grid grid-cols-1 gap-2 sm:grid-cols-2">
                              <div
                                v-for="option in booleanOptions"
                                :key="option.key"
                                class="flex items-center justify-between gap-3 rounded-md border bg-background px-3 py-2.5 transition-colors hover:bg-muted/30"
                              >
                                <UiLabel :for="`option-${option.key}`" class="flex-1 cursor-pointer text-xs font-normal text-foreground sm:text-sm">
                                  {{ option.label }}
                                </UiLabel>
                                <UiSwitch
                                  :id="`option-${option.key}`"
                                  v-model="form[option.key]"
                                  @update:model-value="option.key === 'udp' && (needUdp = true)"
                                />
                              </div>

                              <div class="flex items-center justify-between gap-3 rounded-md border bg-background px-3 py-2.5 transition-colors hover:bg-muted/30">
                                <UiLabel for="surge-doh" class="flex-1 cursor-pointer text-xs font-normal text-foreground sm:text-sm">
                                  Surge DoH
                                </UiLabel>
                                <UiSwitch id="surge-doh" v-model="form.tpl.surge.doh" />
                              </div>

                              <div class="flex items-center justify-between gap-3 rounded-md border bg-background px-3 py-2.5 transition-colors hover:bg-muted/30">
                                <UiLabel for="clash-doh" class="flex-1 cursor-pointer text-xs font-normal text-foreground sm:text-sm">
                                  Clash DoH
                                </UiLabel>
                                <UiSwitch id="clash-doh" v-model="form.tpl.clash.doh" />
                              </div>
                            </div>
                          </div>

                          <UiSeparator />

                          <div class="space-y-3">
                            <div class="flex items-center justify-between gap-2">
                              <UiLabel class="text-xs font-medium text-muted-foreground">自定义参数</UiLabel>
                              <UiButton variant="outline" size="sm" @click="addCustomParam">
                                <Plus class="size-3.5" />
                                添加参数
                              </UiButton>
                            </div>

                            <div v-if="customParams.length" class="space-y-2">
                              <div
                                v-for="(param, index) in customParams"
                                :key="index"
                                class="grid grid-cols-[minmax(0,1fr)_minmax(0,1fr)_auto] items-center gap-2"
                              >
                                <UiInput
                                  v-model="param.name"
                                  :aria-label="`参数 ${index + 1} 名称`"
                                  placeholder="参数名"
                                  class="h-9 bg-card font-mono text-xs"
                                />
                                <UiInput
                                  v-model="param.value"
                                  :aria-label="`参数 ${index + 1} 内容`"
                                  placeholder="参数值"
                                  class="h-9 bg-card font-mono text-xs"
                                />
                                <UiButton
                                  variant="ghost"
                                  size="icon-sm"
                                  :aria-label="`删除参数 ${index + 1}`"
                                  class="text-muted-foreground hover:text-destructive"
                                  @click="customParams.splice(index, 1)"
                                >
                                  <Trash2 class="size-4" />
                                </UiButton>
                              </div>
                            </div>

                            <p v-else class="text-xs leading-relaxed text-muted-foreground">
                              需要更多控制？点击右上角添加自定义查询参数，或查看
                              <a
                                :href="constants.DOC_ADVANCED"
                                target="_blank"
                                rel="noopener noreferrer"
                                class="font-medium text-foreground underline underline-offset-4 hover:opacity-80"
                              >
                                进阶文档 ↗
                              </a>
                            </p>
                          </div>
                        </div>
                      </CollapsibleContent>
                    </UiCollapsible>
                  </template>

                  <div
                    v-else
                    class="flex flex-col gap-3 rounded-lg border border-dashed bg-muted/30 p-4 sm:flex-row sm:items-center sm:justify-between"
                  >
                    <div class="flex items-start gap-3">
                      <span class="mt-0.5 flex size-8 shrink-0 items-center justify-center rounded-md border bg-background text-muted-foreground">
                        <Zap class="size-4" />
                      </span>
                      <div class="space-y-0.5">
                        <p class="text-sm font-medium text-foreground">使用默认后端与规则</p>
                        <p class="text-xs text-muted-foreground">
                          如需指定远程配置、过滤节点或调整参数，可随时切换到进阶模式。
                        </p>
                      </div>
                    </div>
                    <UiButton variant="outline" size="sm" class="shrink-0 self-start sm:self-auto" @click="advanced = '2'">
                      进入进阶模式
                    </UiButton>
                  </div>
                </CardContent>
              </UiCard>
            </div>

            <!-- Right column: Sticky result panel -->
            <aside class="min-w-0 space-y-4 lg:sticky lg:top-20 lg:col-span-5 xl:col-span-4" aria-label="转换结果">
              <UiCard class="gap-5 py-5 sm:py-6">
                <CardHeader class="px-5 sm:px-6">
                  <CardTitle class="text-base">生成结果</CardTitle>
                  <CardDescription>一键生成、复制或直接导入客户端</CardDescription>
                  <CardAction>
                    <UiBadge
                      v-if="customSubUrl"
                      variant="outline"
                      class="border-emerald-500/30 bg-emerald-500/10 text-emerald-700 dark:text-emerald-400"
                    >
                      <span class="size-1.5 rounded-full bg-emerald-500" />
                      已生成
                    </UiBadge>
                    <UiBadge v-else variant="secondary" class="text-muted-foreground">
                      <span class="size-1.5 rounded-full bg-muted-foreground/50" />
                      待生成
                    </UiBadge>
                  </CardAction>
                </CardHeader>

                <CardContent class="space-y-4 px-5 sm:px-6">
                  <!-- Summary receipt -->
                  <div class="space-y-2 rounded-lg border bg-muted/35 p-3.5 text-xs">
                    <div class="flex items-center justify-between gap-3">
                      <span class="text-muted-foreground">目标客户端</span>
                      <span class="font-medium text-foreground">{{ clientLabel }}</span>
                    </div>
                    <div class="flex items-center justify-between gap-3">
                      <span class="text-muted-foreground">转换模式</span>
                      <span class="font-medium text-foreground">{{ advanced === '2' ? '进阶模式' : '基础模式' }}</span>
                    </div>
                    <div class="flex items-center justify-between gap-3">
                      <span class="text-muted-foreground">订阅来源</span>
                      <span class="font-mono font-medium tabular-nums text-foreground">{{ sourceCount }} 条</span>
                    </div>
                    <div v-if="advanced === '2'" class="flex items-center justify-between gap-3">
                      <span class="shrink-0 text-muted-foreground">远程配置</span>
                      <span class="truncate font-medium text-foreground" :title="remoteConfigLabel">
                        {{ remoteConfigLabel }}
                      </span>
                    </div>
                  </div>

                  <!-- Output preview -->
                  <div
                    v-if="!customSubUrl"
                    class="flex flex-col items-center justify-center rounded-lg border border-dashed bg-muted/20 px-4 py-8 text-center"
                  >
                    <span class="mb-3 flex size-10 items-center justify-center rounded-full border bg-background text-muted-foreground shadow-xs">
                      <Link2 class="size-4" />
                    </span>
                    <p class="text-sm font-medium text-foreground">等待生成订阅链接</p>
                    <p class="mt-1 text-xs leading-relaxed text-muted-foreground">
                      在左侧添加订阅链接并确认配置后，点击下方按钮生成。
                    </p>
                  </div>

                  <div v-else class="space-y-3" aria-live="polite">
                    <div class="space-y-2">
                      <div class="flex items-center justify-between gap-2">
                        <UiLabel for="result-url" class="text-xs font-medium text-muted-foreground">
                          专属订阅链接
                        </UiLabel>
                        <span class="inline-flex items-center gap-1 text-xs text-emerald-600 dark:text-emerald-400">
                          <Check class="size-3" />
                          可直接使用
                        </span>
                      </div>
                      <UiTextarea
                        id="result-url"
                        :model-value="customSubUrl"
                        readonly
                        rows="4"
                        spellcheck="false"
                        class="field-sizing-fixed min-h-28 resize-y bg-muted/35 font-mono text-xs leading-relaxed break-all select-all"
                      />
                    </div>

                    <div v-if="shortSubUrl" class="space-y-2 pt-1">
                      <UiLabel for="short-url" class="text-xs font-medium text-muted-foreground">
                        订阅短链接
                      </UiLabel>
                      <div class="flex items-center gap-2">
                        <UiInput
                          id="short-url"
                          :model-value="shortSubUrl"
                          readonly
                          class="h-9 min-w-0 bg-muted/35 font-mono text-xs select-all"
                        />
                        <UiButton
                          variant="outline"
                          size="icon"
                          aria-label="复制短链接"
                          @click="copyResult(shortSubUrl, 'short')"
                        >
                          <Check v-if="copiedKey === 'short'" class="size-4 text-emerald-600 dark:text-emerald-400" />
                          <Copy v-else class="size-4" />
                        </UiButton>
                      </div>
                    </div>
                  </div>

                  <!-- Primary & secondary actions -->
                  <div class="space-y-2.5 pt-1">
                    <UiButton
                      v-if="!customSubUrl"
                      size="lg"
                      class="w-full"
                      :disabled="!canGenerateUrl"
                      @click="makeUrlClick"
                    >
                      <Sparkles class="size-4" />
                      生成订阅链接
                      <ArrowRight class="size-4" />
                    </UiButton>

                    <UiButton
                      v-else
                      size="lg"
                      class="w-full"
                      @click="copyResult(customSubUrl, 'long')"
                    >
                      <Check v-if="copiedKey === 'long'" class="size-4" />
                      <Copy v-else class="size-4" />
                      {{ copiedKey === 'long' ? '已复制到剪贴板' : '复制订阅链接' }}
                    </UiButton>

                    <p class="text-center text-xs text-muted-foreground">
                      <template v-if="!canGenerateUrl">请先在左侧输入订阅链接</template>
                      <template v-else-if="customSubUrl">修改左侧配置后将自动重置，可重新生成</template>
                      <template v-else>生成后可直接复制，或一键导入客户端</template>
                    </p>

                    <UiSeparator class="my-1" />

                    <div class="grid grid-cols-2 gap-2.5">
                      <UiButton
                        variant="outline"
                        size="sm"
                        class="h-9"
                        :disabled="!customSubUrl || shortLoading"
                        @click="makeShortUrlClick"
                      >
                        <LoaderCircle v-if="shortLoading" class="size-3.5 animate-spin" />
                        <Link2 v-else class="size-3.5" />
                        {{ shortLoading ? '生成中…' : '生成短链接' }}
                      </UiButton>
                      <UiButton
                        variant="outline"
                        size="sm"
                        class="h-9"
                        :disabled="!canImportClash"
                        @click="clashInstall"
                      >
                        <ExternalLink class="size-3.5" />
                        导入 Clash
                      </UiButton>
                    </div>
                  </div>
                </CardContent>
              </UiCard>

              <div class="flex items-start gap-3 rounded-xl border border-dashed bg-card/60 px-4 py-3.5 text-xs leading-relaxed text-muted-foreground">
                <ShieldCheck class="mt-0.5 size-4 shrink-0 text-foreground/70" />
                <p>
                  订阅链接在浏览器本地拼接。实际拉取配置时将由所选后端处理，短链与配置上传会请求对应服务，请仅使用你信任的地址。
                </p>
              </div>
            </aside>
          </div>
        </TabsContent>
      </Tabs>
    </main>

    <footer class="border-t border-border/80">
      <div class="mx-auto flex max-w-6xl flex-col gap-2 px-4 py-5 text-xs text-muted-foreground sm:flex-row sm:items-center sm:justify-between sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <span class="font-medium text-foreground">Subweb</span>
          <span class="opacity-40">/</span>
          <span>本地生成 · 隐私优先</span>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <span class="font-mono text-[11px]">{{ backendVersion || 'Powered by Subconverter' }}</span>
          <span class="opacity-40">·</span>
          <a
            :href="constants.PROJECT"
            target="_blank"
            rel="noopener noreferrer"
            class="inline-flex items-center gap-0.5 transition-colors hover:text-foreground"
          >
            GitHub
            <ArrowUpRight class="size-3" />
          </a>
        </div>
      </div>
    </footer>

    <ConfigUploadDialog
      :visible="dialogUploadConfigVisible"
      :loading="uploadLoading"
      :error="uploadError"
      @cancel="dialogUploadConfigVisible = false"
      @confirm="handleConfigUpload"
    />
    <UrlParseDialog
      :visible="dialogLoadConfigVisible"
      :loading="parseLoading"
      :error="parseError"
      @cancel="dialogLoadConfigVisible = false"
      @confirm="handleUrlParse"
    />

    <Transition
      enter-active-class="transition duration-200 ease-out"
      enter-from-class="translate-y-2 opacity-0"
      leave-active-class="transition duration-150 ease-in"
      leave-to-class="translate-y-2 opacity-0"
    >
      <div
        v-if="notice"
        :role="notice.type === 'error' ? 'alert' : 'status'"
        class="fixed right-4 bottom-4 z-50 flex max-w-[min(420px,calc(100vw-2rem))] items-center gap-3 rounded-xl border bg-card px-4 py-3 text-sm text-card-foreground shadow-lg sm:right-6 sm:bottom-6"
        :class="notice.type === 'error' ? 'border-destructive/40' : 'border-border'"
      >
        <CircleAlert v-if="notice.type === 'error'" class="size-4 shrink-0 text-destructive" />
        <CheckCircle2 v-else class="size-4 shrink-0 text-emerald-600 dark:text-emerald-400" />
        <span class="flex-1 leading-snug">{{ notice.text }}</span>
        <button
          type="button"
          aria-label="关闭提示"
          class="shrink-0 rounded-md p-1 text-muted-foreground transition-colors hover:bg-accent hover:text-foreground"
          @click="notice = null"
        >
          <X class="size-3.5" />
        </button>
      </div>
    </Transition>
  </div>
</template>

<script>
import {
  ArrowLeftRight, ArrowRight, ArrowUpRight, BookOpen, Check, CheckCircle2,
  ChevronDown, CircleAlert, Copy, ExternalLink, FileSliders, Info, Link2,
  List, LoaderCircle, Monitor, Moon, Plus, Server, ShieldCheck,
  SlidersHorizontal, Smile, Sparkles, Sun, Trash2, Upload, X, Zap
} from '@lucide/vue'
import Github from '@/components/GithubIcon.vue'
import { CONSTANTS } from '@/config/constants'
import { CLIENT_TYPES } from '@/config/client-types'
import { REMOTE_CONFIGS } from '@/config/remote-configs'
import { useSubscriptionForm, addCustomParam, saveSubUrl } from '@/composables/useSubscriptionForm'
import { useSubscription } from '@/composables/useSubscription'
import { useUrlParser } from '@/composables/useUrlParser'
import { getLocalStorageItem, setLocalStorageItem } from '@/utils/storage'
import { formatErrorMessage, processSubUrl } from '@/utils/formatters'
import { validateBackend } from '@/utils/validators'
import { copyText } from '@/utils/clipboard'
import { http } from '@/services/http'
import { BackendService } from '@/services/backendService'
import { ShortUrlService } from '@/services/shortUrlService'
import { ConfigUploadService } from '@/services/configUploadService'
import { Badge as UiBadge } from '@/components/ui/badge'
import { Button as UiButton } from '@/components/ui/button'
import { Card as UiCard, CardAction, CardContent, CardDescription, CardHeader, CardTitle } from '@/components/ui/card'
import { Collapsible as UiCollapsible, CollapsibleContent, CollapsibleTrigger } from '@/components/ui/collapsible'
import { Input as UiInput } from '@/components/ui/input'
import { Label as UiLabel } from '@/components/ui/label'
import { Select as UiSelect, SelectContent, SelectGroup, SelectItem, SelectLabel, SelectTrigger, SelectValue } from '@/components/ui/select'
import { Separator as UiSeparator } from '@/components/ui/separator'
import { Switch as UiSwitch } from '@/components/ui/switch'
import { Tabs, TabsContent, TabsList, TabsTrigger } from '@/components/ui/tabs'
import { Textarea as UiTextarea } from '@/components/ui/textarea'
import ConfigUploadDialog from '@/components/ConfigUploadDialog.vue'
import UrlParseDialog from '@/components/UrlParseDialog.vue'

const DEFAULT_FORM = useSubscriptionForm().form

export default {
  name: 'Subconverter',
  components: {
    ArrowLeftRight, ArrowRight, ArrowUpRight, BookOpen, Check, CheckCircle2,
    ChevronDown, CircleAlert, Copy, ExternalLink, FileSliders, Github, Info,
    Link2, List, LoaderCircle, Monitor, Moon, Plus, Server, ShieldCheck,
    SlidersHorizontal, Smile, Sparkles, Sun, Trash2, Upload, X, Zap,
    UiBadge, UiButton, UiCard, CardAction, CardContent, CardDescription, CardHeader, CardTitle,
    UiCollapsible, CollapsibleContent, CollapsibleTrigger,
    UiInput, UiLabel, UiSelect, SelectContent, SelectGroup, SelectItem, SelectLabel, SelectTrigger, SelectValue,
    UiSeparator, UiSwitch, Tabs, TabsContent, TabsList, TabsTrigger, UiTextarea,
    ConfigUploadDialog, UrlParseDialog
  },
  data() {
    return {
      ...useSubscriptionForm(),
      constants: CONSTANTS,
      options: { clientTypes: CLIENT_TYPES, remoteConfig: REMOTE_CONFIGS },
      booleanOptions: [
        { key: 'udp', label: '启用 UDP' },
        { key: 'tfo', label: 'TCP Fast Open' },
        { key: 'scv', label: '跳过证书验证' },
        { key: 'appendType', label: '显示节点类型' },
        { key: 'sort', label: '排序节点' },
        { key: 'fdn', label: '过滤非法节点' },
        { key: 'expand', label: '展开规则' },
        { key: 'insert', label: '插入默认节点' },
        { key: 'new_name', label: 'Clash 新字段' }
      ],
      backendVersion: '',
      shortSubUrl: '',
      shortLoading: false,
      uploadLoading: false,
      parseLoading: false,
      uploadError: '',
      parseError: '',
      dialogUploadConfigVisible: false,
      dialogLoadConfigVisible: false,
      customRemote: false,
      advancedOpen: false,
      isDark: false,
      notice: null,
      noticeTimer: null,
      copiedKey: '',
      copiedTimer: null
    }
  },
  computed: {
    homeUrl() { return this.$router.resolve('/').href },
    clientCount() { return Object.keys(CLIENT_TYPES).length },
    clientLabel() { return Object.keys(CLIENT_TYPES).find(key => CLIENT_TYPES[key] === this.form.clientType) || '请选择' },
    sourceCount() { return this.processedSubUrl ? this.processedSubUrl.split('|').length : 0 },
    processedSubUrl() { return processSubUrl(this.form.sourceSubUrl) },
    currentBackend() { return this.form.customBackend.trim() || CONSTANTS.DEFAULT_BACKEND },
    canGenerateUrl() { return Boolean(this.processedSubUrl && this.form.clientType) },
    canImportClash() { return Boolean(this.customSubUrl && ['clash', 'clashr'].includes(this.form.clientType)) },
    remoteSelection() {
      if (this.customRemote) return '__custom__'
      if (!this.form.remoteConfig) return '__default__'
      return REMOTE_CONFIGS.some(group => group.options.some(item => item.value === this.form.remoteConfig))
        ? this.form.remoteConfig
        : '__custom__'
    },
    remoteConfigLabel() {
      if (this.remoteSelection === '__default__') return '后端默认'
      if (this.remoteSelection === '__custom__') return this.form.remoteConfig.trim() ? '自定义链接' : '未填写自定义链接'
      for (const group of REMOTE_CONFIGS) {
        const match = group.options.find(item => item.value === this.form.remoteConfig)
        if (match) return match.label
      }
      return '自定义链接'
    },
    advancedCustomCount() {
      let count = 0
      if (this.form.includeRemarks.trim()) count++
      if (this.form.excludeRemarks.trim()) count++
      if (this.form.filename.trim()) count++
      for (const { key } of this.booleanOptions) {
        if (this.form[key] !== DEFAULT_FORM[key]) count++
      }
      if (this.form.tpl.surge.doh) count++
      if (this.form.tpl.clash.doh) count++
      count += this.customParams.filter(p => p.name.trim() || p.value.trim()).length
      return count
    }
  },
  watch: {
    form: { deep: true, handler() { this.invalidateResult() } },
    customParams: { deep: true, handler() { this.invalidateResult() } },
    advanced() { this.invalidateResult() },
    dialogUploadConfigVisible() { this.uploadError = '' },
    dialogLoadConfigVisible() { this.parseError = '' }
  },
  created() {
    this.form.clientType = CONSTANTS.DEFAULT_CLIENT_TYPE
    if (CONSTANTS.USE_STORAGE) this.form.sourceSubUrl = getLocalStorageItem('sourceSubUrl') || ''
    const savedTheme = getLocalStorageItem('theme')
    this.isDark = savedTheme
      ? savedTheme === 'dark'
      : Boolean(window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches)
    document.documentElement.classList.toggle('dark', this.isDark)
  },
  async mounted() {
    this.backendVersion = await BackendService.getBackendVersion(http)
  },
  beforeUnmount() {
    clearTimeout(this.noticeTimer)
    clearTimeout(this.copiedTimer)
  },
  methods: {
    ...useSubscription(),
    ...useUrlParser(),
    notify(text, type = 'success') {
      clearTimeout(this.noticeTimer)
      this.notice = { text, type }
      this.noticeTimer = setTimeout(() => { this.notice = null }, 5000)
    },
    toggleTheme() {
      this.isDark = !this.isDark
      document.documentElement.classList.toggle('dark', this.isDark)
      setLocalStorageItem('theme', this.isDark ? 'dark' : 'light', 31536000)
    },
    invalidateResult() {
      this.customSubUrl = ''
      this.shortSubUrl = ''
      this.copiedKey = ''
    },
    saveSubUrl() { saveSubUrl(this.form) },
    clearSource() {
      this.form.sourceSubUrl = ''
      if (CONSTANTS.USE_STORAGE) setLocalStorageItem('sourceSubUrl', '', CONSTANTS.CACHE_TTL)
    },
    addCustomParam() { addCustomParam(this.customParams) },
    selectRemoteConfig(value) {
      this.customRemote = value === '__custom__'
      this.form.remoteConfig = value.startsWith('__') ? '' : value
    },
    makeUrlClick() {
      if (!validateBackend(this.currentBackend)) {
        this.notify('请输入有效的 HTTP 或 HTTPS 转换后端地址', 'error')
        return
      }
      const url = this.makeUrl(
        this.form,
        this.advanced,
        this.processedSubUrl,
        this.currentBackend,
        this.customParams,
        this.needUdp
      )
      if (!url) return this.notify('请填写订阅链接并选择客户端', 'error')
      this.customSubUrl = url
      this.shortSubUrl = ''
      this.saveSubUrl()
      this.notify('订阅链接已生成')
    },
    async copyResult(value, key = '') {
      const copied = await copyText(value)
      if (copied && key) {
        clearTimeout(this.copiedTimer)
        this.copiedKey = key
        this.copiedTimer = setTimeout(() => { this.copiedKey = '' }, 2000)
      }
      this.notify(
        copied ? '链接已复制到剪贴板' : '复制失败，请选中链接后手动复制',
        copied ? 'success' : 'error'
      )
    },
    async makeShortUrlClick() {
      if (!this.customSubUrl || this.shortLoading) return
      const source = this.customSubUrl
      this.shortLoading = true
      try {
        const shortUrl = await ShortUrlService.generateShortUrl(http, source)
        if (this.customSubUrl !== source) return
        this.shortSubUrl = shortUrl
        this.notify('短链接已生成')
      } catch (error) {
        this.notify(`短链接获取失败：${formatErrorMessage(error)}`, 'error')
      } finally {
        this.shortLoading = false
      }
    },
    clashInstall() {
      if (!this.canImportClash) return
      window.location.href = `clash://install-config?url=${encodeURIComponent(this.shortSubUrl || this.customSubUrl)}`
    },
    async handleConfigUpload(content) {
      if (!content.trim() || this.uploadLoading) return
      this.uploadError = ''
      this.uploadLoading = true
      try {
        const result = await ConfigUploadService.uploadConfig(http, content)
        if (result.code !== 0 || !result.data?.url) throw new Error(result.msg || '服务未返回配置链接')
        this.form.remoteConfig = result.data.url
        this.customRemote = true
        this.advanced = '2'
        this.dialogUploadConfigVisible = false
        this.notify('配置已上传并填入远程配置，有效期三个月')
      } catch (error) {
        this.uploadError = `配置上传失败：${formatErrorMessage(error)}`
      } finally {
        this.uploadLoading = false
      }
    },
    async handleUrlParse(url) {
      if (this.parseLoading) return
      this.parseError = ''
      this.parseLoading = true
      try {
        await this.parseUrl(url, this.form, this.customParams, ({ needUdp }) => {
          this.needUdp = needUdp
          this.customRemote = false
          this.advanced = '2'
          this.dialogLoadConfigVisible = false
          this.saveSubUrl()
          this.notify('链接已解析，配置已恢复到表单')
        }, error => {
          this.parseError = error
        })
      } finally {
        this.parseLoading = false
      }
    }
  }
}
</script>
